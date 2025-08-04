The below explores logic that checks whether 5GHz subsystem can be enabled and subsequently provides Wireless Carplay capability.

# System-wide 5GHz WLAN availability 

(Java layer + connectionmanager.c)

Checking if 5F adaptation isWLAN5GHzAvailable() = true (Adaptation bit 67,5). 

I am also assuming it checks the WLAN/WiFi adaptations.
  
    boolean defaultValue = false;
        if (this.adaptationData == null) {
            return this.readBooleanFromProperty("isWLAN5GHzAvailable", false);
        }
        return this.getBoolean(67, 5, false);
    }

# Getting GPS location/current country code

GPS coordinates (in WGS84 ticks) are passed to TryMatchLocationData in DSI Location Utils interface
    
    Public class TryMatchLocationData {
        public int latitude;           // GPS latitude
        public int longitude;          // GPS longitude
        public String country;         // Full country name (e.g., "United Kingdom")
        public String countryAbbreviation; // Country code (e.g., "GB")
        // ... other address fields
    }

The navigation database (navdb) processes the coordinates and returns location data including:
* country (full country name)
* countryAbbreviation (ISO country code like "DE", "US") 
For those cars where 5GHz should be allowed but Navdb fails to provide countryu code, there is an option to intercept the above or implement some sort of fakeTryMatchLocation.

# Navigation CCP Service

The information is getting propagated system wide via Navigation CCP Service for various services (also radio, speech, border crossing etc) through
    registerForCountryChanges(NaviCCPCountryChangedListener)

This service is the central hub for system-wide country code propagation, so perhaps instead of 1) we could choose to propagate fake country for specific services from there (or for all registred services...) 

# DSI layer serialization

boolean (5GHz allowed) + int32 (valid flag), transmits it to Java DSIWLANReplyService
Then  DSIWLANReplyService uses updateFiveGHzAllowed(boolean, int) and propagates to multiple listeners.

Another option to force 5GHz support is to overwrite updateFiveGHzAllowed to be always true. But that feels quite late in the process, and there is risks it will be out of sync with what's registered and propagated in stage 1) and 2) 

# DSI to connectionmanager.c

The above is passed to DSI to connectionmanager.c

C++ Side (connectionmanager.c), makes 5GHz regulatory decision from xml, calls DSI interface with boolean + int32 via method ID 70
Managing mcc_countrycode.xml and parsing it to match GPS data with country code, 5GHz availability and channels

    FUN_0003e4b0(auStack_ec,"WLAN Coded");
    local_d4 = 5;
    FUN_0003e4b0(auStack_d0,"WLAN Anpassung");
    local_b8 = 6;
    FUN_0003e4b0(auStack_b4,"WLAN 5GHz Anpassung");
    local_9c = 7;
    FUN_0003e4b0(auStack_98,"VIN received");
    local_80 = 9;
    FUN_0003e4b0(auStack_7c,"Country");
    local_64 = 10;
    FUN_0003e4b0(auStack_60,"Persisted Role");
    local_48 = 0xb;

Handling actual WLAN configuration and persistence storage

# CarPlay specific 5GHz adaptation 

Wireless CP (Java layer + smartphone_integration.c)
    JSON Configuration (enable5GHzCountryAdaption=true), 

although I can't confirm it as I can't see json parsing in smartphone_integration.c...

Checking 5F adaptation data

    isAppleDIO() = true (Adaptation bit 51,0)
    
    isAppleDIOWireless() = true (Adaptation bit 73,3) 
    

# logs and persistence.sqlite

* Persistence.sqlite in partition ID: 6, Key: 2 

(example)

        {
          "LatMCC": "234",
          "Role": 4,
          "Version": 4,
          "WLANAP": { "Active": true, "AuthenticationModel": 1, "Channel": 6, "CryptoModel": 7, ... },
          "WLANAP5": { "Active": true, "Encryption": ... }
        }

* Crahslog/java 

(exaple)
    
        WLAN = 0
        NAV_SATELLITE_MAP = 0
        isWlanModuleActive false
        isWlanModule: false
        WiFiHotspot: false
        isWLANClient: false
        isWLAN5GhzAvailable: false
    
