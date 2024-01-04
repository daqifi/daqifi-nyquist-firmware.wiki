DAQiFi is an open-source data acquisition platform and the Nyquist is a multi-function data acquisition device (DAQ).  This wiki is intended to serve as a reference for the Nyquist device firmware.

## Control Interface
The Nyquist is configured using Standard Commands for Programmable Instruments (SCPI) commands.  SCPI commands are simply text based commands following the [SCPI](https://en.wikipedia.org/wiki/Standard_Commands_for_Programmable_Instruments) protocol.  SCPI commands can be issued directly through USB (virtual COM port) or via TCP.

See [Nyquist SCPI Interface](https://github.com/daqifi/daqifi-nyquist-firmware/wiki/Nyquist-SCPI-Interface) for details.

## Streaming Interface
The Nyquist will respond to SCPI commands with ASCII based responses.  Except when streaming is invoked.  When streaming, the Nyquist encodes device data using [Google's Protocol Buffers](https://protobuf.dev/) (protobuf).  This is an efficient method of sending data in limited bandwidth situations such as WiFi.  The protobuf fields are defined in the [DaqifiOutMessage.proto](https://github.com/daqifi/daqifi-nyquist-firmware/blob/master/board_firmware/firmware/src/nanopb/DaqifiOutMessage.proto) file.