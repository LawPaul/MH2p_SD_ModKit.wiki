# Implementation

The specific implementation of how the MH2p negotiates Android Auto is split across several components:

1. Java code in lsd.jar invokes methods such as connectDevice(), updateDiscoveredDevices() and readyForActivation()  (a lot of it located in de/audi/app/terminalmode).

2. The DSI framework serializes these method calls and their parameters.

3. libdsismartphoneintegrationproxy.so translates the Java method calls into native C function calls.

4. An RPC stub routes these calls to the appropriate C functions in smartphone_integrator.c.

5. The C++ code then executes core parts of the smartphone_integrator logic.

6. The state of connected devices and their connection status is stored using the persistence framework, which relies on an SQLite database.

# Device becoming invalid 
One hypothesis is that MH2p only reactivates a device (whether new or previously connected) if the last connected device becomes invalid (i.e. non-active) rather then detached. This behavior is likely the root cause of the reactivation issue.

    public void readyForActivation(TMDevice deviceToBeActivated) {
                boolean canActivate;
                boolean bl = canActivate = deviceToBeActivated.userAcceptState().is(TMDevice.UserAcceptState.DISCLAIMER_ACCEPTED) ||     AutomaticDeviceActivator.this.configuration.isAutoConnect(deviceToBeActivated);
                if (canActivate) {
                   if (!AutomaticDeviceActivator.this.activeDevice.isValid()) {
                // Proceeds to activate new device 
                // ...
            }
            else
            {
                // Deactivate the new device to prevent it from interfering
    
            }

# Firmware investigation
The possible issue could be that the system is checking previous device validity instead of physical connection state. Even if iPhone is disconnected the device ID is not INVALID. If I got this code right (and it is the code that actually does what I think it's doing) it should check for device NOT_ATTACHED instead.

1. AutomaticDeviceActivator.readyForActivation() Logic:**

P2498 & P9829 (Working):

    } else {
        // Always deactivates when device can't be activated
        AutomaticDeviceActivator.this.deviceManager.control(deviceToBeActivated).deactivateDevice();
    }

*P2834 & P2865 (Broken):*

    } else {
        // BUG: deviceToBeActivated.equals(deviceToBeActivated) is always TRUE
        if (!deviceToBeActivated.equals(deviceToBeActivated)) {
            AutomaticDeviceActivator.this.deviceManager.control(deviceToBeActivated).deactivateDevice();
        }
    }

2. DeviceManager.requestActivation() Logic:

P2498 & P9829 (Working):

    `this.runningActivationRequest = deviceToBeActivated;
    DeviceManager.this.control(DeviceManager.this.currentActiveDevice).deactivationConfirmed();
    // Always calls deactivation - ensures clean state`

P2834 & P2865 (Broken):

    if (!deviceToBeActivated.getTmDevice().equals(DeviceManager.this.currentActiveDevice)) {
        DeviceManager.this.control(DeviceManager.this.currentActiveDevice).deactivationConfirmed();
    } else {
        // Skips deactivation - problematic for state cleanup
    }

3. TMDeviceControl.changeConnectionState() Validation:

P2498 & P9829 (Working):

    if (wasChanged) {
        this.deviceControlToDeviceManager.notifyAboutChange(this.tmDevice, reason);
    }
    // No extra disclaimer validation during state changes`

P2834 & P2865 (Broken):

    if (wasChanged) {
        if (newState.is(TMDevice.ConnectionState.ACTIVE)) {
            boolean accepted = this.tmDevice.userAcceptState().is(TMDevice.UserAcceptState.DISCLAIMER_ACCEPTED);
            this.tmDevice.setSelected(accepted);
            if (!accepted) {
                this.deactivateDevice(); // Can cause race conditions
            }
    }
        this.deviceControlToDeviceManager.notifyAboutChange(this.tmDevice, reason);
    }



Summary of root cause hypothesis:
The Android Auto USB reconnection can be caused by multiple compound issues introduced in later firmwares:

    AutomaticDeviceActivator bug - devices that should be deactivated weren't being deactivated
    DeviceManager conditional logic - incomplete state cleanup during device switching
    TMDeviceControl extra validation - race condition with disclaimer state loading
 
Based on analysis of several firmwares there are some possible fixes:

Fix 1:  AutomaticDeviceActivator.java - Remove Logical Bug in Device Activation Logic

The most critical fix - remove the 
    AutomaticDeviceActivator.this.activeDevice == TMDevice.INVALID 
condition that makes device activation too aggressive

Fix 2: DeviceManager.java - Restore Reliable State Cleanup
Revert the conditional deactivation logic back to always ensuring proper state cleanup by calling deactivationConfirmed()

Fix 3:  TMDeviceControl.java - Remove Race Condition-Prone Validation
Remove the problematic disclaimer validation logic from changeConnectionState method:

    First phone connects → Activates normally
    Second phone connects → Becomes active, first phone properly deactivated
    First phone reconnects → Should now activate successfully instead of failing


