# 1. Java tooling
Modern decompilers output java that often won’t compile back to 1.4 or will reference methods missing on MH2p. It’s worth getting ##j2sdk1.4.2_01## to avoid surprises.

`javac -source 1.4 -target 1.4 -classpath `\path\to\lsd\classes`

# 2. Risk of in-car testing
When you hit a critical exception that crashes a core component; RCC (the secondary CPU) will repeatedly reset MMX (main SoC).
- If you’ve enabled SSH or failsafe.sh method from modkit, the risk is lower, you’ll still have a path to remove a broken JAR.
- I’m testing a method to load JARs from SD card, so you can remove it during the boot-loop and the system will fall back to the stock.

# 3. Useful logs
Sloginfo, MH2p UART and DSI trace.

# 4. sloginfo 
Running `sloginfo > log` during a normal boot/run gives you a huge amount of info.

# 5.  UART access
If you want full system messages, connect a terminal to the MH2p UART. You’ll see everything and it also acts as another “rescue path” if you end up in a boot loop,  https://www.scribd.com/document/849387823/Connecting-TTL-adapter-to-UART-on-quadlock-VAG-MIB2

<img width="992" height="977" alt="image" src="https://github.com/user-attachments/assets/366c0ede-e4c1-4f85-8260-c8abb8e8ba84" />

# 6. Enabling DSI trace

For DSI events over the telnet port, edit 
`/mnt/app/eso/hmi/traceConfig.properties` 
and add the ##telnet## to 
`use.appender=client,**telnet**`

Unless you want to mess with `pfctl` change port to one of the open ones: 
`appender.telnet.port=16001`

Then uncomment events you want to trace i.e. 
`org.dsi.ifc.phonemanager.DSIPhoneManager=full`

# 7. Java log levels

Configured in 
`/mnt/app/eso/hmi/lsd/lsd.sh`, the script that runs j9 on lsd.jar.

Example (tweak for whatever you’re analysing): 
`VMOPTIONS="$VMOPTIONS -DLOG=App=200000000,App.TerminalMode=200000000,App.TerminalMode.Main=200000000"
VMOPTIONS="$VMOPTIONS -DSLOG=Ext.Startup=5,Fw.Error=2,App=5,App.TerminalMode=5,App.TerminalMode.Main=5"`

# 8. Crashlogs

If a component fails to start, MH2p will dump sloginfo, environment, and various diagnostics baked into a ZIP under 
`/mnt/crashlogs` 
Retrieve it via SCP or modkit.