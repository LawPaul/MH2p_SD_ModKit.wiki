# Prerequisites:
- PL2303TA cable [driver (sometimes auto installs)](https://prolificusa.com/product/pl2303gc-usb-full-uart-bridge-controller-gpio/)
- laptop
- [PuTTY](https://www.putty.org/)
# Process:
1. Connect wires from PL2303TA cable to MH2p. In picture, GND: black, RX: green, TX: white. Confirm the colors for your specific cable, some switch green and white. GND needs to be attached to the metal housing with tape or friction. RX and TX need to be pushed as far as they go into the connector. Tape can be used to hold them in place.

![GND, RX, TX wires attached to MH2p](https://github.com/user-attachments/assets/e11bef59-4995-400c-b43f-2ffd104a9155)

Connector diagram showing where RX & TX wires should go:

![Connector diagram showing where RX & TX wires should go](https://github.com/user-attachments/assets/22dbc938-880a-4172-a7cd-88cc6a03427e)

2. Connect PL2303TA cable to Windows computer, wait for driver to install (if it does not auto install, driver is available from Prolific USA)
3. Open Device Manager, cable should show up with COM# next to it, remember that number

![Device Manager](https://github.com/user-attachments/assets/fc8bf259-23aa-4967-a7f5-a7ee76c2a075)

4. Open PuTTY
Connection Type: Serial

Serial line: COM#

Speed: 115200

![PuTTY](https://github.com/user-attachments/assets/a46ca8c5-0ff5-4702-9370-d8e48a47f737)

Choose open button in bottom right corner

5. If the cables are connected well and MH2p is running, you will see many log messages in PuTTY.

