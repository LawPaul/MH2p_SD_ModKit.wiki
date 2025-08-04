The specific implementation of how the MH2p negotiates Android Auto is split across several components:

1. Java code in lsd.jar invokes methods such as connectDevice(), updateDiscoveredDevices() and readyForActivation()  (a lot of it located in de/audi/app/terminalmode).

2. The DSI framework serializes these method calls and their parameters.

3. libdsismartphoneintegrationproxy.so translates the Java method calls into native C function calls.

4. An RPC stub routes these calls to the appropriate C functions in smartphone_integrator.c.

5. The C code then executes core parts of the smartphone_integrator logic.

6. The state of connected devices and their connection status is stored using the persistence framework, which relies on an SQLite database.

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


