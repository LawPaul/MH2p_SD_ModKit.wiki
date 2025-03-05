Emergency SWUP can be used to recover from a boot loop and install an update when the system is not running correctly.
1. Establish a [UART connection](https://github.com/LawPaul/MH2p_SD_ModKit/wiki/Development:-UART-connection) with MH2p
2. Pull the fuse for MH2p; on a Macan it is fuse 3 (bottom to top) in fuse holder E (far right fuse holder) in the rear relay and fuse carrier.
3. Insert an SD card or flash drive with an update on it (this can be the ModKit with a mod for cleaning up or collecting information on the issue).
4. The E key will need to be held at MH2p startup to trigger the emergency software update mode. While holding the E key in PuTTY, insert fuse to start MH2p.
4. Emergency software update mode will start where updates can be applied from removable media.