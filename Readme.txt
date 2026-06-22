# ChangeLog......

[2020-08-26]
    
1. Issue Resolve: 
    Descr: Schema error in stop Transaction
    Resolve:Corrected
    
2. Issue Resolve:
    Descr: ClockAllignedDataInterval ReadOnly: 
    Resoive: Made it readonly False.

3. Issue Resolve:
    Descr: ConnectorPhaseRotation key not available: 
    Resoive: Added along with ConnectorPhaseRotationMaxLength key

4. Issue Resolve:
    Descr: Reservation is non persistent, as per fortum this should be persistent across power cycle...
    Reslove: Modified, now reservation is now persistent across power cycle, hard reset &  soft reset. 

5. Issue Resolve:
    Descr: Upon Remote unavailability Connector goes into EvConnecetd and opens up charging start
    Resolve: issue not seen in City_Charger_DC_DC sim, Resolved in single onboard connector 

Notes:
    Testing required for reservation feature.
    Testing required for single gun charging, states machine changed.
        
[2020-10-08]

1. Adding support for Door Open Alarm
    #Treated as system Alarm
    
2. Adding Support for GCheck
    #Treated as system alarm

3. Support for DoorOpen Bypass
    #Indication on GUI 
    
[2020-10-11]
   
    1. Bug Fix- Metering issue in BharatCharger_DC and BharatCharger_DC_AC  

[2020-10-22]
    
    1. Bug Fix- multiple stop Tx sending upon poweron for powerloss transactions. 

[2020-11-05]
    1. filname changed to fuileName in "Get Diagnostics Responce" to comply schema upon error receved from fortum server...
    
-------------------------------------------------------------------------------------------------------------------------------------------------------------- 
[2020-11-19]
    1. added AC connector support in con1 and new configuration "CITY_CHARGER_AC_AC" in app.ini

-------------------------------------------------------------------------------------------------------------------------------------------------------------- 
[24-NOV-2020]
       - Bug Fixing in mainwindow0.cpp - it on sysfault of con2 application was crashing
       - Logic of pheripheral boards reset improved... Now Pheripheral boards power will only be reset if that board reports at least once non-fault state
       - This will eliminate unnecessory boards reset if one board is permanently faulty
       - Bug Fixed at periodic transaction meter update to database.
       
-------------------------------------------------------------------------------------------------------------------------------------------------------------- 
[07-Dec-2020]
       - Charging Control Enum Expanded to add new value prepare as below
                enum class XBUS_ChargingControl_OBJID
                {
                    Start	=  ((int)XBUS_OBJ_GRP::GRP_0 << 4) | 0,
                    Stop,
                    Suspend,
                    resume,
                    standby,
                    reset,
                    lock,
                    unlock,
                    prepare,
                };
            
      - Charging Control Command (XBUS_ChargingControl_OBJID::Prepare) issued upon auth.
        if EV is not connected while auth is performed (applicable for GB/T, CCS, Chademo, Type2 connectors)
      
      - New Unavailability Reason "OcupiedInPowerShare" is added in StatusFlags as below. 
      
                struct __attribute__((__packed__)) StatusFlags
                {
                    uint8_t emmergency:1;   // Emmergency, no charging possible...leads to NotReady State
                    uint8_t powerloss:1;        // PowerLoss ,no charging possible...leads to NotReady State
                    uint8_t psufail:1;          // all fail, no charging possible...leads to NotReady State
                    uint8_t psucommfail:1;      // io communication with psu_cpu , no charging possible- leads to NotReady
                    uint8_t intialising:1;      // board intialising
                    uint8_t updating:1;         // firmware update in progress
                    uint8_t otherfailure:1;     // Some other fauilure leades to Not Ready
                    uint8_t sysfault:1;         // System fault on Main Controller leads to CCB become NotRerady
                    uint8_t psuPartialFail:1;   // Still charging possible, its just a warning
                    uint8_t psuDerated:1;       // Still charging possible, its just a warning (Dearating may be self by Psus are CCB controlled because temperature reaching to threshold)
                    uint8_t GuntempHigh:1;      // Gun temp high
                    uint8_t GuntempHighDeration:1;
                    uint8_t PsutempHighDeration:1;
                    uint8_t occupiedInPowerShare:1;   // Occupied by other connector (Power Sharing)
                    uint8_t res:1;  //
                };
 
        If x connector is engaged in sharing power in another connector due to dynamic charging, then x connector should change to "Not Ready State" and set this flag.  
        EV-MCU sends Vendor_Error_Code "SysCcbOccupied" = 0x1004013
        
                   - Massage "Connect EV an then Authorise" is added on screen for Chademo Charging.
-------------------------------------------------------------------------------------------------------------------------------------------------------------- 
[26-DEC-2020]
                   - Bug Fix VIN or MAC update to Server via CP Data transfer Req
                   - in case OCPP server is online , VIN/MAC is sent after Charging Started
                   - in case OCPP server is offline, VIN/MAC is sent after start transaction responce
                   - Data Trasnfer request for both VIN/MAC is same , only differetiation is in formating like VIN is normal while MAC is 6 Bytes HEX printes in format xx-xx-xx-xx-xx-xx
 
--------------------------------------------------------------------------------------------------------------------------------------------------------------
[11-JAN-2020]
                   - Bug Fix local transction display when ocpp disabled
                   - Bug Fix Simulteneous OTP & RFID operation conflict resolved
[18-JAN-2020]
                   - added support for EVDC1D board
 
[20-JAN-2020]
                   - corrected LED2 &  LED3 in EVDC1-D
                    
[22-JAN-2021]       
                   - StartTransactionIdInvalid Key by passed in freemode.
                      continue charging in any case when recieve invalid ID on start transaction responce   

 
[27-JAN-2021]
                   - LED3 is used as charging LED in case of Bharat Charger Single Gun Charger ellse LED2 is used as gun 1 charging
 
[29-JAN-2021]
                   - TimeDate Sync from OCPP server bug corrected  for EVDC1-D board

[12-FEB-2021] -
                   - Reduced CC check Debounce Wait time on Bharat Charger Single Gun Config to improve EVConnection/Disconnection sense lagging
                   - EVConnect Debounce Time = 2 Seconds, EvDisconnect Debounce Time = 2 Seconds;
 
                   - Fixed hanging as Stop page on case Basecom and possibility in other configs also
                   -    Found that disconnect-standby operation missed some times while some one trying to start charging / swipe cared before Controller sense 
                   -    disconnected. As result connector stays permanently in disconnected state - do not go in standby
                   -    Changes: 
                            1. Now sending standby on event handler itself -  effected- all connectors
                   -        2. Restricted card swipe & otp start to connector available/EvConnected state only
                   -
                   - Bug Fix - incorrect stopping state printing from SECC.CPP - No impact on operation
                   - state change log to console_log saparated from updateConnectirUI, to avoid duplicate print on display refresh - no impact on operation
[18 FEB 2021]
                   - j1939 buffer increaded to 500 msgs
                   - secc state processing loop changed to 100ms while charging
                   - CCS tx done from j1939 thread for better periodicity, time 125ms
[02 MAR 2021]
                   - Fixing Connector2 Bug showing dash on SOC and 0 on demand
[03 MAR 2021]
                   - Bug Fix - Conx "Local Start Attempt" and "Local Stop Attempt" console massage bug fixed. 
                                it was printing con5 in place of con3 and printing con2 in place of con3 for CCS_AC_CHA configuration.
                   - Bug Fix - Charging Report letters cropping Fixed.
                   -
                   - Feature Improvement - Inlet Contactor timeout start and to be switched off upon timeout if charging stopped. 
                                           It will not wait for discconnect!!!
                                         
                   - Feature Improvement - General Stop Reasons appended, CCS Stop Reasons added, AC Charging Stop Reasons added
                   - Feature Improvement - Charging Screens readjusted to avoid Lavel word cropping.
                   -
                   - New Implement - Implemented VinToSkipInsulation on OnbBharatCharger.
                                   - Two new settings on onbBharatChargerConfig Con1_SkipInsulation = Enable/Disable & Con1_Vin_ToSkipInsulation = <Vin to be skiped>;
                                   - Added "Enable" support for app.ini Bool settings
                                   - Requires old app.ini to be deleted. Application automatically copies new app.ini upon start.

[08-MAR-2021]
                    - Blocked precautionary standby massages. Thease were causing overrun issue in CCB.
                    
[09-MAR-2021]
                    - Bug Fix Lowinsulation bypass for Bharat Charger, Was left unblock while charging...

                    
[15-MAR-2021]
                    - "Remaining Time (Hrs)" Croping in charging page Fixed in both connectors
                    -  Added New Charger Configuration "CITY_CHARGER_CCS"   - features as below:
                                                                                - ConnectorsCount = 1
                                                                                - Con1_Name  = CCS
                                                                                - Con1_Type  = XbusCCS
                                                                                - Con1_Capacity = 75
                                                                                - Con1_Xbus_Canport = can0
                                                                                - Con1_TempDisplay = OFF
                                                                                - RcdAlarmEnable = ON
                                                                                - EarthFaultAlarmEnable = OFF
                                                                                - DoorOpenAlarmEnable = OFF
                                                                                - DoorOpenBypassEnable = OFF
[12-APR-2021]
                    - BugFix - Meter Stop value 0 on PowerLoss 

[13-APR-2021]
                    - Bug Fix   -   VIN trialing 0 printing

[29-Jun-2021]
                    - Added support  for 120 Volt rectifiers



[26-Aug-2021]
                    - Changing Versioning System added new no Buildno, removed engg, odd build nos will be test versions and even build nos will be release versions
                    - Added new configuration in ini "CHARGER/Version_BuildNo" ON/OFF By default ON
                    - Added new configuration in ini "CHARGER/Version_BuildDate" ON/OFF by Default ON
                    - Added new configuration in ini "CHARGER/Version_BuildTime" ON/OFF by Default OFF

[31 Aug -2021]
                    - Fixed ocpp - VENDER NAME Delta Electronics
                    - Fixed Charge Box No : MAC ID

[13-Sept-2021]
                    - Fixed ACEM KWH getting -ive in DC001 during  PowerFail in mid of charging

[14-Sept-2021]
                    - Version to Change to M14 Delta CCS IMD & Delta GBT IMD support addded.
                    - Affected Chargers  -  High Voltage Chargers. Bharat chargers has no impact
                    - By Default IMD_Monitoring is off. Needs to Enable in Charging Application Setting if system use Delta IMDs.

[18-Oct-2021]
                    - Ocpp Time Synce (improvement for xxxx1C board)
[14-Nov-2021]
                    - Fwupdate (improvement for Evdc 1D board)
                    
#MCA200_M_15 ------------------------------------------------------------------------------------------------------------

[18-Nov-2021]
                    - 15 Days Logs have been included in Get Dignostic Update
                    - Build no incremented to 15
                    
#MCA200_M_16 ------------------------------------------------------------------------------------------------------------

[04-Apr-2022]
                    - Remote Change Availability Bug Fixed.
                    - Charger will treat available for occupied
                    
#MCA200_M_30 ------------------------------------------------------------------------------------------------------------

[13-Feb-2023]
		     - Added last communication state in case of CCS; [EVCSCCS-13] 
		     - Added output power deration based on gun temperature, for Bharat DC-001; [EVCSB15KW-1]
                     - Bug fix, Finish page not creating sometimes; [EVCSCCS-15]

#MCA200_M_33 ------------------------------------------------------------------------------------------------------------

[7-Apr-2023]
                     - Changes to store last communication state in database
                     - Charging successful indicator in finish page 

#MCA200_M_35 ------------------------------------------------------------------------------------------------------------

[2-May-2023]
                     - Error code implementation
                     - Screensaver implementation

#MCA200_M_36 ------------------------------------------------------------------------------------------------------------

[19-May-2023]
                     - Bug fix, MAC address (VIN) is not sent to OCPP server; [EVCSCCS-32]

#MCA200_M_37 ------------------------------------------------------------------------------------------------------------

[06-Oct-2023]
                     - Added cabinet temperature hysteresis; [EVCSCCS-69]

#MCA200_M_38 ------------------------------------------------------------------------------------------------------------

[03-Nov-2023]
                     - Bug Fix : 3 gun AC config charger is not working [EVCSCCS-51]
                     - Set Fan Control off for AC connector [EVCSCCS-64]
                     - Implementation of Preset Functionality to solve Negative Balance Issue [EVCSCCS-68]
                     - Set SendVin config true by default  

#MCA200_M_39 -------------------------------------------------------------------------------------------------------------

[22-Feb-2024]
                     - Sending offline finishing status for Preset functionality
                     - Set finishing status info to stop reason
                     - DB migration through application
                     - SendVIN format change for JioBP

#MCA200_M_41 -------------------------------------------------------------------------------------------------------------

[19-Mar-2024]

		    - Auto Charge Implementation

#MCA200_M_42 -------------------------------------------------------------------------------------------------------------

[20-Aug-2024]
		    - Removing SwitchedOff string from UI page [EVCSCCS-228]
		    - Removing Switched Off String for Connector 2 and 3
		    - Disabling the auto charge in offline mode
		    - TML - Remote Wired
		    - TML - Hooter setup
		    - TML - AutoStop Soc
                    - Added DB config scripts


#MCA200_M_50 -------------------------------------------------------------------------------------------------------------

[07-Mar-2025]
                    - ACEM Integration for CCS

#MCA200_M_51 -------------------------------------------------------------------------------------------------------------

[18-Mar-2025]
                    - ACEM Integration for GB/t

#MCA200_M_52 -------------------------------------------------------------------------------------------------------------

[23-Mar-2025]
                    - bug fix - OTP caching Restricted

#MCA200_M_53 -------------------------------------------------------------------------------------------------------------

[25-Mar-2025]
                    - Customization for Adani Logo

#MCA200_M_54 -------------------------------------------------------------------------------------------------------------

[25-Mar-2025]
                    - BugFix - ACEM button issue

#MCA200_M_55 -------------------------------------------------------------------------------------------------------------

[25-Mar-2025]
                    - Gun Cycle count

#MCA200_M_59 -------------------------------------------------------------------------------------------------------------

[03-Apr-2025]
                    - Adani Req - Boot Notification
                    - Adani Req - Admin Page with reboot button
                    - Adani Req - Negative Charging
                    - Adani Req - Status Notification
                    - SPD Fail string changed to SPD Triger

