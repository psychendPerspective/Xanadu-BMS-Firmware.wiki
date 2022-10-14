Welcome to the Xanadu BMS-Firmware RoadMap Checklist!

-  Add Cycle Count implementation and SoH algorithm
-  Implement Ah and Wh counter
-  Store state variables in SD card state logging, and read state variables during start up (Cycle count, SoH, SoC, Ah, Wh counters)
-  Internal resistance measurement algorithm
-  Add calculation of coulombic efficiency, to check battery health
-  Implement equivalent cirucit model representation
-  Implement SoC with EKF
-  Range Remaining and Estimation of time remaining 
-  SD card logging with file creation based on RTC
-  Save SoC to EEPROM and read from EEPROM when flash memory hasn't changed
-  Test discharge throttle parameters before low voltage cutffs with VESC.
-  Implement config of added feautures to Xanadu-BMS-Tool : Config RTC, SoC algorithm method, SD card log extraction, etc from the tool.
-  Change code architecture, Implement lower power consumption modes, reduce polling/blocking code
-  Migrate codebase to ChibiOS/NuttX
-  Mapping modes and power delivery strategies in tandem with the VESC
