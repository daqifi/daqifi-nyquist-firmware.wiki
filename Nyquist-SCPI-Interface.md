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
| SYSTem:LOG? | | | SCPI_SysLogGet |
| SYSTem:ECHO | Set echo for use with terminal/human readable. Default = 1. | SYSTem:ECHO 0 turns off echo. SYSTem:ECHO 1 turns on echo. | SCPI_SetEcho | | SYSTem:ECHO? | Get echo status. | | SCPI_GetEcho |
| SYSTem:FORceBoot | Force bootloader. | | SCPI_ForceBootloader |
| SYSTem:SERialNUMber? | | | SCPI_GetSerialNumber |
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
| SYSTem:BAT:STAT? | | | SCPI_BatteryStatusGet |
| SYSTem:BAT:LEVel? | | | SCPI_BatteryLevelGet |
| SYSTem:POWer:STATe? | | | SCPI_GetPowerState |
| SYSTem:POWer:STATe | | | SCPI_SetPowerState |
|<strong>DIO Commands</strong>|
| DIO:PORt:DIRection | Sets Digital Port Direction | | SCPI_GPIODirectionSet |
| DIO:PORt:DIRection? | Gets Digital Port Direction | | SCPI_GPIODirectionGet |
| DIO:PORt:STATe | | | SCPI_GPIOStateSet |
| DIO:PORt:STATe? | | | SCPI_GPIOStateGet |
| DIO:PORt:ENAble | Enables Digital Port | | SCPI_GPIOEnableSet |
| DIO:PORt:ENAble? | Get Digital Port Enabled State | | SCPI_GPIOEnableGet |

## WiFi Commands
| SCPI Command | Description | Example | Firmware Callback |
| -- | -- | -- | -- |
| SYSTem:COMMunicate:LAN:ENAbled? | | | SCPI_LANEnabledGet |
| SYSTem:COMMunicate:LAN:ENAbled | | | SCPI_LANEnabledSet |
| SYSTem:COMMunicate:LAN:NETType? | 1 = WDRV_NETWORK_TYPE_INFRASTRUCTURE4 = WDRV_NETWORK_TYPE_SOFT_AP | | SCPI_LANNetTypeGet |
| SYSTem:COMMunicate:LAN:NETType | 1 = WDRV_NETWORK_TYPE_INFRASTRUCTURE4 = WDRV_NETWORK_TYPE_SOFT_AP | | SCPI_LANNetTypeSet |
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
| SYSTem:COMMunicate:LAN:AvSSID? | Returns available SSIDs *Must use SYSTem:COMMunicate:LAN:AvSSIDScan before using this command | | SCPI_LANAVSsidGet | | SYSTem:COMMunicate:LAN:SECurity? | 0 = WDRV_SECURITY_OPEN1 = WDRV_SECURITY_WEP_402 = WDRV_SECURITY_WEP_1043 = WDRV_SECURITY_WPA_AUTO_WITH_PASS_PHRASE6 = WDRV_SECURITY_WPS_PUSH_BUTTON7 = WDRV_SECURITY_WPS_PIN | | SCPI_LANSecurityGet | 
| SYSTem:COMMunicate:LAN:SECurity | 0 = WDRV_SECURITY_OPEN1 = WDRV_SECURITY_WEP_402 = WDRV_SECURITY_WEP_1043 = WDRV_SECURITY_WPA_AUTO_WITH_PASS_PHRASE6 = WDRV_SECURITY_WPS_PUSH_BUTTON7 = WDRV_SECURITY_WPS_PIN | | SCPI_LANSecuritySet | 
| SYSTem:COMMunicate:LAN:PASs | | | SCPI_LANPasskeySet | 
| SYSTem:COMMunicate:LAN:PASSCHECK | | | SCPI_LANPasskeyCheck | 
| SYSTem:COMMunicate:LAN:DISPlay | | | SCPI_NotImplemented | 
| SYSTem:COMMunicate:LAN:APPLY | | | SCPI_LANSettingsApply | 
| SYSTem:COMMunicate:LAN:LOAD | | | SCPI_LANSettingsLoad | 
| SYSTem:COMMunicate:LAN:SAVE | | | SCPI_LANSettingsSave | 
| SYSTem:COMMunicate:LAN:FACRESET | | | SCPI_LANSettingsFactoryLoad | 
| SYSTem:COMMunicate:LAN:CLEAR | | | SCPI_LANSettingsClear |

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
| SYSTem:StartStreamData | | | SCPI_StartStreaming | 
| SYSTem:StopStreamData | | | SCPI_StopStreaming | 
| SYSTem:StreamData? | | 
| SCPI_IsStreaming | 
| SYSTem:STReam:FORmat<span> </span><em style="box-sizing: border-box;">&lt;format&gt;,&lt;TestData_Len&gt;</em><span> </span>| **Argument 1: **<span> </span><em style="box-sizing: border-box;">&lt;format&gt;</em></p><ul style="box-sizing: border-box; padding-left: 2rem; margin-top: 0px; margin-bottom: 1rem; color: rgb(33, 37, 41); font-family: system-ui, -apple-system, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, &quot;Noto Sans&quot;, &quot;Liberation Sans&quot;, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li style="box-sizing: border-box;">0 = Protobuf</li><li style="box-sizing: border-box;">1 = JSON</li><li style="box-sizing: border-box;">2 = TestData<span> </span><strong style="box-sizing: border-box; font-weight: bolder;">Argument 2 (optional):</strong><em style="box-sizing: border-box;">&lt;TestData_Len&gt;</em></li><li style="box-sizing: border-box;">Specifies the length of TestData.</li><li style="box-sizing: border-box;">This field is applicable only when<span> </span><em style="box-sizing: border-box;">&lt;format&gt;</em><span> </span>is set to 2 (TestData).</li><li style="box-sizing: border-box;">By default the<span> </span><em style="box-sizing: border-box;">&lt;TestData_Len&gt;</em><span> </span>= 0 (dynamic length which varies during run-time). The length of the TestData will be equal to the number of bytes written to the buffer upon calling<span> </span><em style="box-sizing: border-box;"><strong style="box-sizing: border-box; font-weight: bolder;">Nanopb_Encode()</strong></em>.</li></ul><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 1rem; color: rgb(33, 37, 41); font-family: system-ui, -apple-system, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, &quot;Noto Sans&quot;, &quot;Liberation Sans&quot;, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="box-sizing: border-box; font-weight: bolder;">Additional notes:</strong><span> </span>TestData format is useful to run communication tests. In this mode, the program will first encode the stream data using<span> </span><em style="box-sizing: border-box;"><strong style="box-sizing: border-box; font-weight: bolder;">Nanopb_Encode()</strong></em>, then fill up the write buffer with dummy data until it reaches the length specified by ** &lt;TestData_Len&gt;**.The packet structure for TestData is demonstrated below:<em style="box-sizing: border-box;">Byte [0]</em><span> </span>- The first byte is always a<span> </span><strong style="box-sizing: border-box; font-weight: bolder;">'#'</strong><span> </span>, which indicates a header byte.<em style="box-sizing: border-box;">Byte [1] - Byte [4]</em><span> </span>- 32-bit tick in 1 millisecond resolution.<span> </span><em style="box-sizing: border-box;">Byte [5] - Byte [6]</em><span> </span>- 16-bit cycle counter, increments every packet. Useful for packet loss detection.<em style="box-sizing: border-box;">Byte [7] - Byte [TestData_Len-5]</em><span> </span>- padded with Dummy Data<span> </span><strong style="box-sizing: border-box; font-weight: bolder;">'.'</strong><span> </span><em style="box-sizing: border-box;">Byte [TestData_Len-4] - Byte[TestData_Len-3]</em><span> </span>- 16-bit checksum using simple addictive summation.<span> </span><em style="box-sizing: border-box;">Byte [TestData_Len-2] - Byte[TestData_Len-1]</em><span> </span>- 2 bytes delimiter<span> </span><strong style="box-sizing: border-box; font-weight: bolder;">'\r\n'</strong><span> </span>| SYSTem:STReam:FORmat 2,1000Sets the stream format to TestData with fixed length at 1000 bytes (maximum length).</p><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 1rem; color: rgb(33, 37, 41); font-family: system-ui, -apple-system, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, &quot;Noto Sans&quot;, &quot;Liberation Sans&quot;, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">| SCPI_SetStreamFormat | | SYSTem:STReam:FORmat? | | | SCPI_GetStreamFormat | | SYSTem:STReam:Stats? | Get run-time statistics for streaming task. | Send:SYSTem:STReam:Stats? Response:&lt;USBOverflow&gt;,&lt;TCPOverflow&gt;,&lt;DIOSampleListOverflow&gt;,&lt;AinSampleListOverflow&gt;r\n | | | SYSTem:STReam:ClearStats | Clear all the run-time statistics for streaming task. | | | |<span> </span><strong style="box-sizing: border-box; font-weight: bolder;">FreeRTOS</strong><span> </span>| | | | | SYSTem:OS:Stats? | Get FreeRTOS run-time statistics. | Send:SYSTem:OS:Stats? Response:&lt;Run Time Stats&gt;\r\n &lt;Run Time Stats&gt; is a human readable (ASCII) table that shows the amount of time each task has spent in the Running state (how much CPU time each task has consumed). The data is provided as both an absolute and a percentage value. | | |<span> </span><strong style="box-sizing: border-box; font-weight: bolder;">Testing</strong><span> </span>| | BENCHmark? | | | SCPI_NotImplemented | | NULL | | | SCPI_NotImplemented |</p><!--EndFragment-->
</body>
</html>SCPI Command	Description	Example	Firmware Callback
*CLS			
| | SCPI_CoreCls | | *ESE | | | SCPI_CoreEse | | *ESE? | | | SCPI_CoreEseQ | | *ESR? | | | SCPI_CoreEsrQ | | *IDN | | | SCPI_CoreIdnQ | | *OPC | | | SCPI_CoreOpc | | *OPC? | | | SCPI_CoreOpcQ | | *RST | | | SCPI_CoreRst | | *SRE | | | SCPI_CoreSre | | *SRE? | | | SCPI_CoreSreQ | | *STB? | | | SCPI_CoreStbQ | | *TST? | | | SCPI_CoreTstQ | | *WAI | | | SCPI_CoreWai | | SYSTem:ERRor? | | | SCPI_SystemErrorNextQ | | SYSTem:ERRor:NEXT? | | | SCPI_SystemErrorNextQ | | SYSTem:ERRor:COUNt? | | | SCPI_SystemErrorCountQ | | SYSTem:VERSion? | | | SCPI_SystemVersionQ | | STATus:QUEStionable? | | | SCPI_StatusQuestionableEventQ | | STATus:QUEStionable:EVENt? | | | SCPI_StatusQuestionableEventQ | | STATus:QUEStionable:ENABle | | | SCPI_StatusQuestionableEnable | | STATus:QUEStionable:ENABle? | | | SCPI_StatusQuestionableEnableQ | | STATus:PRESet | | | SCPI_StatusPreset | | System | | SYSTem:REboot | | | SCPI_Reset | | HELP | | | SCPI_Help | | SYSTem:SYSInfoPB? | Returns protobuf message with board information - actual message fields are listed below this section. | | SCPI_SysInfoGet | | SYSTem:LOG? | | | SCPI_SysLogGet | | SYSTem:ECHO | Set echo for use with terminal/human readable. Default = 1. | SYSTem:ECHO 0 turns off echo. SYSTem:ECHO 1 turns on echo. | SCPI_SetEcho | | SYSTem:ECHO? | Get echo status. | | SCPI_GetEcho | | SYSTem:FORceBoot | Force bootloader. | | SCPI_ForceBootloader | | SYSTem:SERialNUMber? | | | SCPI_GetSerialNumber | | | | | | | STATus:OPERation? | | | SCPI_NotImplemented | | STATus:OPERation:EVENt? | | | SCPI_NotImplemented | | STATus:OPERation:CONDition? | | | SCPI_NotImplemented | | STATus:OPERation:ENABle | | | SCPI_NotImplemented | | STATus:OPERation:ENABle? | | | SCPI_NotImplemented | | STATus:QUEStionable:CONDition? | | | SCPI_NotImplemented | | SYSTem:COMMunication:TCPIP:CONTROL? | | | SCPI_NotImplemented | | Power | | SYSTem:BAT:STAT? | | | SCPI_BatteryStatusGet | | SYSTem:BAT:LEVel? | | | SCPI_BatteryLevelGet | | SYSTem:POWer:STATe? | | | SCPI_GetPowerState | | SYSTem:POWer:STATe | | | SCPI_SetPowerState | | DIO | | DIO:PORt:DIRection | Sets Digital Port Direction | | SCPI_GPIODirectionSet | | DIO:PORt:DIRection? | Gets Digital Port Direction | | SCPI_GPIODirectionGet | | DIO:PORt:STATe | | | SCPI_GPIOStateSet | | DIO:PORt:STATe? | | | SCPI_GPIOStateGet | | DIO:PORt:ENAble | Enables Digital Port | | SCPI_GPIOEnableSet | | DIO:PORt:ENAble? | Get Digital Port Enabled State | | SCPI_GPIOEnableGet | | WiFi | | SYSTem:COMMunicate:LAN:ENAbled? | | | SCPI_LANEnabledGet | | SYSTem:COMMunicate:LAN:ENAbled | | | SCPI_LANEnabledSet | | SYSTem:COMMunicate:LAN:NETType? | 1 = WDRV_NETWORK_TYPE_INFRASTRUCTURE4 = WDRV_NETWORK_TYPE_SOFT_AP | | SCPI_LANNetTypeGet | | SYSTem:COMMunicate:LAN:NETType Shape1[FN-91](https://daqifi.atlassian.net/browse/FN-91) BACKLOG | 1 = WDRV_NETWORK_TYPE_INFRASTRUCTURE4 = WDRV_NETWORK_TYPE_SOFT_AP | | SCPI_LANNetTypeSet | | SYSTem:COMMunicate:LAN:IPV6? | | | SCPI_LANIpv6Get | | SYSTem:COMMunicate:LAN:IPV6 | | | SCPI_LANIpv6Set | | SYSTem:COMMunicate:LAN:ADDRess? | | | SCPI_LANAddrGet | | SYSTem:COMMunicate:LAN:ADDRess | | | SCPI_LANAddrSet | | SYSTem:COMMunicate:LAN:MASK? | | | SCPI_LANMaskGet | | SYSTem:COMMunicate:LAN:MASK | | | SCPI_LANMaskSet | | SYSTem:COMMunicate:LAN:GATEway? | | | SCPI_LANGatewayGet | | SYSTem:COMMunicate:LAN:GATEway | | | SCPI_LANGatewaySet | | SYSTem:COMMunicate:LAN:DNS1? | | | SCPI_LANDns1Get | | SYSTem:COMMunicate:LAN:DNS1 | | | SCPI_LANDns1Set | | SYSTem:COMMunicate:LAN:DNS2? | | | SCPI_LANDns2Get | | SYSTem:COMMunicate:LAN:DNS2 | | | SCPI_LANDns2Set | | SYSTem:COMMunicate:LAN:MAC? | | | SCPI_LANMacGet | | SYSTem:COMMunicate:LAN:MAC | | | SCPI_LANMacSet | | SYSTem:COMMunicate:LAN:CONnected? | | | SCPI_NotImplemented | | SYSTem:COMMunicate:LAN:HOST? | | | SCPI_LANHostnameGet | | SYSTem:COMMunicate:LAN:HOST | | | SCPI_LANHostnameSet | | SYSTem:COMMunicate:LAN:SSID? | | | SCPI_LANSsidGet | | SYSTem:COMMunicate:LAN:SSID | | | SCPI_LANSsidSet | | SYSTem:COMMunicate:LAN:AvSSIDScan | Scans for available SSIDs | | SCPI_LANAVSsidScan | | SYSTem:COMMunicate:LAN:AvSSID? | Returns available SSIDs *Must use SYSTem:COMMunicate:LAN:AvSSIDScan before using this command | | SCPI_LANAVSsidGet | | SYSTem:COMMunicate:LAN:SECurity? | 0 = WDRV_SECURITY_OPEN1 = WDRV_SECURITY_WEP_402 = WDRV_SECURITY_WEP_1043 = WDRV_SECURITY_WPA_AUTO_WITH_PASS_PHRASE6 = WDRV_SECURITY_WPS_PUSH_BUTTON7 = WDRV_SECURITY_WPS_PIN | | SCPI_LANSecurityGet | | SYSTem:COMMunicate:LAN:SECurity | 0 = WDRV_SECURITY_OPEN1 = WDRV_SECURITY_WEP_402 = WDRV_SECURITY_WEP_1043 = WDRV_SECURITY_WPA_AUTO_WITH_PASS_PHRASE6 = WDRV_SECURITY_WPS_PUSH_BUTTON7 = WDRV_SECURITY_WPS_PIN | | SCPI_LANSecuritySet | | SYSTem:COMMunicate:LAN:PASs | | | SCPI_LANPasskeySet | | SYSTem:COMMunicate:LAN:PASSCHECK | | | SCPI_LANPasskeyCheck | | SYSTem:COMMunicate:LAN:DISPlay | | | SCPI_NotImplemented | | SYSTem:COMMunicate:LAN:APPLY | | | SCPI_LANSettingsApply | | SYSTem:COMMunicate:LAN:LOAD | | | SCPI_LANSettingsLoad | | SYSTem:COMMunicate:LAN:SAVE | | | SCPI_LANSettingsSave | | SYSTem:COMMunicate:LAN:FACRESET | | | SCPI_LANSettingsFactoryLoad | | SYSTem:COMMunicate:LAN:CLEAR | | | SCPI_LANSettingsClear | | ADC | | MEASure:VOLTage:DC? | | | SCPI_ADCVoltageGet | | ENAble:VOLTage:DC | | Enable Ch0: ENAble:VOLTage:DC 0,1 Enable Ch1: ENAble:VOLTage:DC 1,1Enable all channels: ENAble:VOLTage:DC 65535 | SCPI_ADCChanEnableSet | | ENAble:VOLTage:DC? | | | SCPI_ADCChanEnableGet | | SOURce:VOLTage:LEVel | | | SCPI_NotImplemented | | CONFigure:ADC:SINGleend | | | SCPI_ADCChanSingleEndSet | | CONFigure:ADC:SINGleend? | | | SCPI_ADCChanSingleEndGet | | CONFigure:ADC:RANGe | | | SCPI_ADCChanRangeSet | | CONFigure:ADC:RANGe? | | | SCPI_ADCChanRangeGet | | CONFigure:ADC:CHANnel | Enable particular channel for streaming. | Enable Ch0: CONFigure:ADC:CHANnel 0,1 Enable Ch0: CONFigure:ADC:CHANnel 1,1Enable all channels CONFigure:ADC:CHANnel 65535 | SCPI_NotImplemented | | CONFigure:ADC:CHANnel? | | | SCPI_NotImplemented | | CONFigure:ADC:chanCALM | Sets the m calibration value on a single channel | CONFigure:ADC:chanCALM ${CH} ${Double} - Sets the m (slope) calibration value on a channel to any value | SCPI_ADCChanCalmSet | | CONFigure:ADC:chanCALB | Sets the b calibration value on a single channel | CONFigure:ADC:chanCALB ${CH} ${Double} - Sets the b (intercept) calibration value on a channel to any value | SCPI_ADCChanCalbSet | | CONFigure:ADC:chanCALM? | Gets the m calibration value on a single channel | CONFigure:ADC:chanCALM? ${CH} - Gets the m (slope) calibration value for a channel | SCPI_ADCChanCalmGet | | CONFigure:ADC:chanCALB? | Gets the b calibration value on a single channel | CONFigure:ADC:chanCALB? ${CH} - Gets the b (intercept) calibration value for a channel | SCPI_ADCChanCalbGet | | CONFigure:ADC:SAVEcal | Saves the current ADC calibration values for all channels | CONFigure:ADC:SAVEcal - Saves the current m (slope) and b (intercept) calibration values for all channels | SCPI_ADCCalSave | | CONFigure:ADC:SAVEFcal | Saves the current ADC calibration values for all channels to the factory calibration NVM location | CONFigure:ADC:SAVEFcal - Saves the current m (slope) and b (intercept) calibration values as factory values for all channels | SCPI_ADCCalFSave | | CONFigure:ADC:LOADcal | Loads the (user) ADC calibration values for all channels | CONFigure:ADC:LOADcal - Loads the user m (slope) and b (intercept) calibration values for all channels | SCPI_ADCCalLoad | | CONFigure:ADC:LOADFcal | Loads the (factory) ADC calibration values for all channels | CONFigure:ADC:LOADFcal - Loads the factory m (slope) and b (intercept) calibration values for all channels | SCPI_ADCCalFLoad | | CONFigure:ADC:USECal | Sets the global ADC calibration setting to use either factory (0) or user (1) calibration values - this also stores the setting in NVM | CONFigure:ADC:USECal - Sets the global factory (0) or user (1) calibration values and stores the preference in NVM | SCPI_ADCUseCalSet | | CONFigure:ADC:USECal? | Gets the global ADC calibration setting - factory (0) or user (1) | CONFigure:ADC:USECal? - Returns the global ADC calibration values for all channels | SCPI_ADCUseCalGet | | SPI | | OUTPut:SPI:WRIte | | | SCPI_NotImplemented | | Streaming | | SYSTem:StartStreamData | | | SCPI_StartStreaming | | SYSTem:StopStreamData | | | SCPI_StopStreaming | | SYSTem:StreamData? | | | SCPI_IsStreaming | | SYSTem:STReam:FORmat <format>,<TestData_Len> | **Argument 1: ** <format>

0 = Protobuf
1 = JSON
2 = TestData Argument 2 (optional):<TestData_Len>
Specifies the length of TestData.
This field is applicable only when <format> is set to 2 (TestData).
By default the <TestData_Len> = 0 (dynamic length which varies during run-time). The length of the TestData will be equal to the number of bytes written to the buffer upon calling Nanopb_Encode().
Additional notes: TestData format is useful to run communication tests. In this mode, the program will first encode the stream data using Nanopb_Encode(), then fill up the write buffer with dummy data until it reaches the length specified by ** <TestData_Len>**.The packet structure for TestData is demonstrated below:Byte [0] - The first byte is always a '#' , which indicates a header byte.Byte [1] - Byte [4] - 32-bit tick in 1 millisecond resolution. Byte [5] - Byte [6] - 16-bit cycle counter, increments every packet. Useful for packet loss detection.Byte [7] - Byte [TestData_Len-5] - padded with Dummy Data '.' Byte [TestData_Len-4] - Byte[TestData_Len-3] - 16-bit checksum using simple addictive summation. Byte [TestData_Len-2] - Byte[TestData_Len-1] - 2 bytes delimiter '\r\n' | SYSTem:STReam:FORmat 2,1000Sets the stream format to TestData with fixed length at 1000 bytes (maximum length).

| SCPI_SetStreamFormat | | SYSTem:STReam:FORmat? | | | SCPI_GetStreamFormat | | SYSTem:STReam:Stats? | Get run-time statistics for streaming task. | Send:SYSTem:STReam:Stats? Response:<USBOverflow>,<TCPOverflow>,<DIOSampleListOverflow>,<AinSampleListOverflow>r\n | | | SYSTem:STReam:ClearStats | Clear all the run-time statistics for streaming task. | | | | FreeRTOS | | | | | SYSTem:OS:Stats? | Get FreeRTOS run-time statistics. | Send:SYSTem:OS:Stats? Response:<Run Time Stats>\r\n <Run Time Stats> is a human readable (ASCII) table that shows the amount of time each task has spent in the Running state (how much CPU time each task has consumed). The data is provided as both an absolute and a percentage value. | | | Testing | | BENCHmark? | | | SCPI_NotImplemented | | NULL | | | SCPI_NotImplemented |