# SCPI Parameter Syntax
| Hexadecimal | #HFF | |
| --- | --- | --- |
| Octal | #Q77 | | 
| Binary | #B11 | | 
| String | "text", 'text' | String parameters with spaces must be enclosed in quotations. Example: SYSTem:COMMunicate:LAN:SSID "test me" NOTE: String parameters without spaces do not require quotations. |

# List of SCPI Commands
## System Commands
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| SYSTem:REboot | Reboots device. | | SCPI_Reset | 
| help| | | SCPI_Help | 
| SYSTem:SYSInfoPB? | Returns protobuf message with board information - actual message fields are listed below this section. | | SCPI_SysInfoGet |
| SYSTem:INFo? | Get human-readable system information including detailed power state names (STANDBY, POWERED_UP, etc.), battery voltage, charge state, network config, and system status | | SCPI_SystemInfo |
| SYSTem:LOG? | | | SCPI_SysLogGet |
| SYSTem:ECHO | Set echo for use with terminal/human readable. Default = 1. | SYSTem:ECHO -1 turns off all echoed characters. SYSTem:ECHO 0 turns off echo but leaves DAQiFi> prompt. SYSTem:ECHO 1 turns on echo.  | SCPI_SetEcho | | SYSTem:ECHO? | Get echo status. | | SCPI_GetEcho |
| SYSTem:FORceBoot | Force bootloader. | | SCPI_ForceBootloader |
| SYSTem:SERialNUMber? | | | SCPI_GetSerialNumber |
| SYSTem:USB:SetTransparentMode | Set USB transparent mode for WINC1500 firmware updates (0=SCPI mode, 1=transparent mode) | SYSTem:USB:SetTransparentMode 0 | SCPI_UsbSetTransparentMode |
| STATus:OPERation? | | | SCPI_NotImplemented | 
| STATus:OPERation:EVENt? | | | SCPI_NotImplemented | 
| STATus:OPERation:CONDition? | | | SCPI_NotImplemented | 
| STATus:OPERation:ENABle | | | SCPI_NotImplemented | 
| STATus:OPERation:ENABle? | | | SCPI_NotImplemented |
| STATus:QUEStionable:CONDition? | | | SCPI_NotImplemented |
| SYSTem:COMMunication:TCPIP:CONTROL? | | | SCPI_NotImplemented |

## Power Commands
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| SYSTem:BAT:STATus? | Get external power source type (0=none, 1=unknown, 2=1A charger, 3=2A charger, 4=USB 100mA, 5=USB 500mA) NOTE: Misnamed - returns power source, not battery status | | SCPI_BatteryStatusGet |
| SYSTem:BAT:LEVel? | Get battery charge level percentage (0-100) | | SCPI_BatteryLevelGet |
| SYSTem:POWer:STATe? | Get power state. Returns binary values:<br>• **0** = STANDBY (device in low-power mode)<br>&nbsp;&nbsp;- On USB power: MCU remains on, 3.3V rail enabled<br>&nbsp;&nbsp;- On battery power: MCU powers off to save battery<br>• **1** = POWERED (device fully operational)<br>&nbsp;&nbsp;- Maps to internal states POWERED_UP or POWERED_UP_EXT_DOWN<br>&nbsp;&nbsp;- All systems operational, ADC readings valid<br><br>Device automatically manages 3.3V rail to prevent power loss on USB disconnect | | SCPI_GetPowerState |
| SYSTem:POWer:STATe | Set power state:<br>• **0** = STANDBY (low-power mode)<br>• **1** = POWERED (fully operational) | SYSTem:POWer:STATe 1 | SCPI_SetPowerState |
| SYSTem:POWer:OTG? | Get OTG boost mode status (0=off, 1=on) | | SCPI_GetOTGMode |
| SYSTem:POWer:OTG | Set OTG boost mode:<br>• **0** = Disable OTG<br>• **1** = Enable battery boost operation<br><br>**Notes:**<br>• OTG provides 5V output from battery<br>• Cannot be enabled while USB is connected<br>• Disable when no longer needed to save battery | SYSTem:POWer:OTG 1 | SCPI_SetOTGMode |
| SYSTem:FORce5V5POWer:STATe | Force enable/disable external 5V supply (overrides automatic control) | SYSTem:FORce5V5POWer:STATe 1 | SCPI_Force5v5PowerStateSet |

## DIO Commands
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| DIO:PORt:DIRection | Sets Digital Port Direction. First parameter is the DIO number. Second parameter is for Direction, '0' for input and '1' for output. | DIO:PORt:DIRection 0,1 | SCPI_GPIODirectionSet |
| DIO:PORt:DIRection? | Gets Digital Port Direction. Parameter passed is the DIO number whose Direction needs to be checked. | DIO:PORt:DIRection? 0 | SCPI_GPIODirectionGet |
| DIO:PORt:STATe | Sets Digital Port State. First parameter is the DIO number. Second parameter is for State, '0' for LOW State and '1' for HIGH State. | DIO:PORt:STATe 0,1 | SCPI_GPIOStateSet |
| DIO:PORt:STATe? | Gets Digital Port State. Parameter passed is the DIO number whose State needs to be checked. | DIO:PORt:STATe? 0 | SCPI_GPIOStateGet |
| DIO:PORt:ENAble | Enables Digital Port. This command should be used everytime a new DIO needs to be used, before using commands like DIO:PORt:DIRection, and DIO:PORt:STATe. The parameter passed should be '1' to Enable the DIO port. | DIO:PORt:ENAble 1 | SCPI_GPIOEnableSet |
| DIO:PORt:ENAble? | Gets Digital Port Enabled State. | DIO:PORt:ENAble? | SCPI_GPIOEnableGet |

## PWM Commands
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| PWM:CHannel:FREQuency | Sets the Frequency of a PWM channel (0,3,4,5,6,7) in Hz | PWM:CHannel:FREQuency 0,10000 | SCPI_PWMChannelFrequencySet |
| PWM:CHannel:FREQuency? | Gets the PWM frequencty in Hz. Parameter passed is the PWM channel number. | PWM:CHannel:FREQuency? 0 | SCPI_PWMChannelFrequencyGet |
| PWM:CHannel:DUTY | Sets the duty cycle of a PWM channel in percentage | PWM:CHannel:DUTY 0,50 | SCPI_PWMChannelDUTYSet
| PWM:CHannel:DUTY? | Gets the duty cycle of a PWM channel in percentage. Parameter passed is the PWM channel number. | PWM:CHannel:DUTY? 0 | SCPI_PWMChannelDUTYGet
| PWM:CHannel:ENable| Enable PWM in a particular channel. This command should be used everytime a new PWM channel needs to be used, before using commands like PWM:CHannel:FREQuency, and PWM:CHannel:DUTY. | PWM:CHannel:ENable 0,1 (Enable PWM in channel 0), PWM:CHannel:ENable 0,0 (Disable PWM in channel 0) | SCPI_PWMChannelEnableSet
| PWM:CHannel:ENable? | Check is PWM is enabled in a channel. Parameter passed is the PWM channel number that needs to be checked. | PWM:CHannel:ENable? 0 | SCPI_PWMChannelEnableGet

## WiFi Commands
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| SYSTem:COMMunicate:LAN:ENAbled? | | | SCPI_LANEnabledGet |
| SYSTem:COMMunicate:LAN:ENAbled | | | SCPI_LANEnabledSet |
| SYSTem:COMMunicate:LAN:NETType? | 1 = NETWORK_TYPE_INFRASTRUCTURE <br>4 = NETWORK_TYPE_SOFT_AP | | SCPI_LANNetTypeGet |
| SYSTem:COMMunicate:LAN:NETType | 1 = NETWORK_TYPE_INFRASTRUCTURE <br>4 = NETWORK_TYPE_SOFT_AP | | SCPI_LANNetTypeSet |
| SYSTem:COMMunicate:LAN:IPV6? | | | SCPI_LANIpv6Get | | SYSTem:COMMunicate:LAN:IPV6 | | | SCPI_LANIpv6Set |
| SYSTem:COMMunicate:LAN:ADDRess? | | | SCPI_LANAddrGet | 
| SYSTem:COMMunicate:LAN:ADDRess | | | SCPI_LANAddrSet | 
| SYSTem:COMMunicate:LAN:MASK? | | | SCPI_LANMaskGet | 
| SYSTem:COMMunicate:LAN:MASK | | | SCPI_LANMaskSet | 
| SYSTem:COMMunicate:LAN:GATEway? | | | SCPI_LANGatewayGet | 
| SYSTem:COMMunicate:LAN:GATEway | | | SCPI_LANGatewaySet | 
| SYSTem:COMMunicate:LAN:DNS1? | | | SCPI_LANDns1Get | 
| SYSTem:COMMunicate:LAN:DNS1 | | | SCPI_LANDns1Set | 
| SYSTem:COMMunicate:LAN:DNS2? | | | SCPI_LANDns2Get | 
| SYSTem:COMMunicate:LAN:DNS2 | | | SCPI_LANDns2Set | 
| SYSTem:COMMunicate:LAN:MAC? | | | SCPI_LANMacGet | 
| SYSTem:COMMunicate:LAN:MAC | | | SCPI_LANMacSet | 
| SYSTem:COMMunicate:LAN:CONnected? | | | SCPI_NotImplemented | 
| SYSTem:COMMunicate:LAN:HOST? | | | SCPI_LANHostnameGet | 
| SYSTem:COMMunicate:LAN:HOST | | | SCPI_LANHostnameSet | 
| SYSTem:COMMunicate:LAN:SSID? | | | SCPI_LANSsidGet | 
| SYSTem:COMMunicate:LAN:SSID | | | SCPI_LANSsidSet | 
| SYSTem:COMMunicate:LAN:AvSSIDScan | Scans for available SSIDs | | SCPI_LANAVSsidScan |
| SYSTem:COMMunicate:LAN:AvSSID? | Returns available SSIDs *Must use SYSTem:COMMunicate:LAN:AvSSIDScan before using this command | | SCPI_LANAVSsidGet |
| SYSTem:COMMunicate:LAN:SECurity? | 0 = OPEN <br>~1 = WEP_40~ <br>~2 = WEP_104~ <br>3 = WPA_AUTO_WITH_PASS_PHRASE <br> ~4 = WPA_DEPRECATED~ <br>5 = 802_1X (future implementation) <br> 6 = 802_1X_MSCHAPV2 (future implementation) <br>~7 = WPS_PUSH_BUTTON~ <br>~8 = WPS_PIN~ <br>9 = 802_1X_TLS (future implementation) | | SCPI_LANSecurityGet | 
| SYSTem:COMMunicate:LAN:SECurity | 0 = OPEN <br>~1 = WEP_40~ <br>~2 = WEP_104~ <br>3 = WPA_AUTO_WITH_PASS_PHRASE <br> ~4 = WPA_DEPRECATED~ <br>5 = 802_1X (future implementation) <br> 6 = 802_1X_MSCHAPV2 (future implementation) <br>~7 = WPS_PUSH_BUTTON~ <br>~8 = WPS_PIN~ <br>9 = 802_1X_TLS (future implementation)  | | SCPI_LANSecuritySet | 
| SYSTem:COMMunicate:LAN:PASs | | | SCPI_LANPasskeySet | 
| SYSTem:COMMunicate:LAN:PASSCHECK | | | SCPI_LANPasskeyCheck | 
| SYSTem:COMMunicate:LAN:DISPlay | | | SCPI_NotImplemented | 
| SYSTem:COMMunicate:LAN:APPLY | | | SCPI_LANSettingsApply | 
| SYSTem:COMMunicate:LAN:LOAD | | | SCPI_LANSettingsLoad | 
| SYSTem:COMMunicate:LAN:SAVE | | | SCPI_LANSettingsSave | 
| SYSTem:COMMunicate:LAN:FACRESET | | | SCPI_LANSettingsFactoryLoad | 
| SYSTem:COMMunicate:LAN:CLEAR | | | SCPI_LANSettingsClear |
| SYSTem:COMMUnicate:LAN:FWUpdate | Sets the serial interface to transparent mode for WINC1500 WiFi module firmware updates, bypassing the SCPI interface.<br><br>**Command Sequence to enter WINC FW update mode:**<br>1. SYSTem:POWer:STATe 1 <br>2. SYSTem:COMMUnicate:LAN:FWUpdate <br>3. SYSTem:COMMUnicate:LAN:APPLY <br><br>**Now, flash using the MCHP winc_flash_tool.cmd**<br><br>**Command Sequence to exit WINC FW update mode:**<br>1. SYSTem:USB:SetTransparentMode 0<br>2. SYSTem:COMMunicate:LAN:ENabled 1<br>3. SYSTem:COMMUnicate:LAN:APPLY<br><br>**Note:** This uses the same transparent mode functionality as SYSTem:USB:SetTransparentMode | | |
## ADC Commands
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| MEASure:VOLTage:DC? | | | SCPI_ADCVoltageGet | 
| ENAble:VOLTage:DC | | Enable Ch0: ENAble:VOLTage:DC 0,1 Enable Ch1: ENAble:VOLTage:DC 1,1Enable all channels: ENAble:VOLTage:DC 65535 | SCPI_ADCChanEnableSet | 
| ENAble:VOLTage:DC? | | | SCPI_ADCChanEnableGet | 
| SOURce:VOLTage:LEVel | | | SCPI_NotImplemented | 
| CONFigure:ADC:SINGleend | | | SCPI_ADCChanSingleEndSet | 
| CONFigure:ADC:SINGleend? | | | SCPI_ADCChanSingleEndGet | 
| CONFigure:ADC:RANGe | | | SCPI_ADCChanRangeSet | 
| CONFigure:ADC:RANGe? | | | SCPI_ADCChanRangeGet | 
| CONFigure:ADC:CHANnel | Enable particular channel for streaming. | Enable Ch0: CONFigure:ADC:CHANnel 0,1 Enable Ch0: CONFigure:ADC:CHANnel 1,1Enable all channels CONFigure:ADC:CHANnel 65535 | SCPI_NotImplemented | 
| CONFigure:ADC:CHANnel? | | | SCPI_NotImplemented | 
| CONFigure:ADC:chanCALM | Sets the m calibration value on a single channel | CONFigure:ADC:chanCALM ${CH} ${Double} - Sets the m (slope) calibration value on a channel to any value | SCPI_ADCChanCalmSet | 
| CONFigure:ADC:chanCALB | Sets the b calibration value on a single channel | CONFigure:ADC:chanCALB ${CH} ${Double} - Sets the b (intercept) calibration value on a channel to any value | SCPI_ADCChanCalbSet | 
| CONFigure:ADC:chanCALM? | Gets the m calibration value on a single channel | CONFigure:ADC:chanCALM? ${CH} - Gets the m (slope) calibration value for a channel | SCPI_ADCChanCalmGet | 
| CONFigure:ADC:chanCALB? | Gets the b calibration value on a single channel | CONFigure:ADC:chanCALB? ${CH} - Gets the b (intercept) calibration value for a channel | SCPI_ADCChanCalbGet | 
| CONFigure:ADC:SAVEcal | Saves the current ADC calibration values for all channels | CONFigure:ADC:SAVEcal - Saves the current m (slope) and b (intercept) calibration values for all channels | SCPI_ADCCalSave | 
| CONFigure:ADC:SAVEFcal | Saves the current ADC calibration values for all channels to the factory calibration NVM location | CONFigure:ADC:SAVEFcal - Saves the current m (slope) and b (intercept) calibration values as factory values for all channels | SCPI_ADCCalFSave | 
| CONFigure:ADC:LOADcal | Loads the (user) ADC calibration values for all channels | CONFigure:ADC:LOADcal - Loads the user m (slope) and b (intercept) calibration values for all channels | SCPI_ADCCalLoad | 
| CONFigure:ADC:LOADFcal | Loads the (factory) ADC calibration values for all channels | CONFigure:ADC:LOADFcal - Loads the factory m (slope) and b (intercept) calibration values for all channels | SCPI_ADCCalFLoad | 
| CONFigure:ADC:USECal | Sets the global ADC calibration setting to use either factory (0) or user (1) calibration values - this also stores the setting in NVM | CONFigure:ADC:USECal - Sets the global factory (0) or user (1) calibration values and stores the preference in NVM | SCPI_ADCUseCalSet | 
| CONFigure:ADC:USECal? | Gets the global ADC calibration setting - factory (0) or user (1) | CONFigure:ADC:USECal? - Returns the global ADC calibration values for all channels | SCPI_ADCUseCalGet | 

## SPI Commands
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| OUTPut:SPI:WRIte | | | SCPI_NotImplemented | 

## Streaming Commands
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| SYSTem:StartStreamData | Start streaming of enabled channels at specified frequency (1-1000Hz). | SYSTem:StartStreamData 100 - Starts streaming data at 100Hz. | SCPI_StartStreaming | 
| SYSTem:StopStreamData | | | SCPI_StopStreaming | 
| SYSTem:StreamData? | | | SCPI_IsStreaming | 
| SYSTem:STReam:FORmat <br> \<format\>,\<TestData_Len\>| Argument 1: \<format\> <ul><li> 0 = Protobuf</li> <li> 1 = JSON</li><li> 2 = TestData</li></ul> <br> Argument 2 (optional):\<TestData_Len\><ul><li>Specifies the length of TestData.</li><li>This field is applicable only when \<format\> is set to 2 (TestData).</li><li>By default the \<TestData_Len\> = 0 (dynamic length which varies during run-time). The length of the TestData will be equal to the number of bytes written to the buffer upon calling Nanopb_Encode().</li></ul> Additional notes: TestData format is useful to run communication tests. In this mode, the program will first encode the stream data using Nanopb_Encode(), then fill up the write buffer with dummy data until it reaches the length specified by \<TestData_Len\>. The packet structure for TestData is demonstrated below: <br><br> Byte [0] - The first byte is always a '#', which indicates a header byte. <br><br> Byte [1] - Byte [4] - 32-bit tick in 1 millisecond resolution. <br><br> Byte [5] - Byte [6] - 16-bit cycle counter, increments every packet. Useful for packet loss detection. <br><br> Byte [7] - Byte [TestData_Len-5] - padded with Dummy Data. <br><br> Byte [TestData_Len-4] - Byte[TestData_Len-3] - 16-bit checksum using simple additive summation. <br><br> Byte [TestData_Len-2] - Byte[TestData_Len-1] - 2 bytes delimiter '\r\n' | SYSTem:STReam:FORmat 2,1000 <br> Sets the stream format to TestData with fixed length at 1000 bytes (maximum length). | SCPI_SetStreamFormat |
| SYSTem:STReam:FORmat? | | | SCPI_GetStreamFormat |
| SYSTem:STReam:Stats? | Get run-time statistics for streaming task. | Send: <br> SYSTem:STReam:Stats? <br><br> Response: <br> \<USBOverflow\>,\<TCPOverflow&gt\>,\<DIOSampleListOverflow\>,\<AinSampleListOverflow\>r\n | | 
| SYSTem:STReam:ClearStats | Clear all the run-time statistics for streaming task. | | |

## SD Logging Commands
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| SYSTem:STORage:SD:ENAble | Enable (1) or disable (0) logging to the SD card. <br> Lan must be disabled first to enable SD|SYSTem:POWer:STATe 1<br>SYSTem:COMMunicate:LAN:ENAbled 0<br>SYSTem:COMMunicate:LAN:APPLY<br>SYSTem:STORage:SD:ENAble 1<br>SYSTem:STORage:SD:LOGging "sample.bin"<br>SYSTem:STReam:FORmat 1<br>ENAble:VOLTage:DC 0,1<br>SYSTem:StartStreamData 10<br>SYSTem:StopStreamData |SCPI_StorageSDEnableSet|
| SYSTem:STORage:SD:LOGging <"fileName.bin"> | File name in quotes, which will be created or appended if already existing | | SCPI_StorageSDLoggingSet|
| SYSTem:STORage:SD:LIST? | Gets the available filenames from the SD card. | | SCPI_StorageSDListDir|
| SYSTem:STORage:SD:GET <"file name.bin">| Transmits the logged data file from the SD card. | | SCPI_StorageSDGetData|

## FreeRTOS Commands
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| SYSTem:OS:Stats? | Get FreeRTOS run-time statistics. | Send: <br> SYSTem:OS:Stats? <br><br> Response: <br> \<Run Time Stats\>\r\n <br><br> \<Run Time Stats\> is a human readable (ASCII) table that shows the amount of time each task has spent in the Running state (how much CPU time each task has consumed). The data is provided as both an absolute and a percentage value. | |

 
