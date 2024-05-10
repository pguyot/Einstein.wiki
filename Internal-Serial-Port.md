## Introduction ##

MP2x00 devices have an internal serial port connector. The official purpose is a connection to an optional internal modem. The case has a cutout in the back to fit a telephone jack. 

A document named "Internal Serial Slot Designer's Guide" made it into the archives and gives very nice insight into the many capabilities of this port. Note however, that the document was not finalized and does contain errors. Information on this page is based on actual measurements and existing deices.

## Hardware ##

To access the port, the back of the MP2x00 case must be removed. There are a few square centimeters of space in the case that can be used for a small (1994), or huge (2024) PCB, holding a modem and other things. The header on the main board is a JAE IL-WX-32PB, the receptacle on the modem is a JAE IL-WX-32SB. These connectors are no longer made, but can be found with a bit of luck.

The port has 32 pins. Pin 1 is at the to right when looking at the modem (or top left when looking at the bottom of the MP2x00 PCB):

| Function | Name |   | # | # |   | Name | Function |
| -------: | ---: | - | - | - | - | :--- | :------- |
| Modem Ring Indicator | ModemRI | > | 17 | 1 | > | PortSelect | internal modem card may use modem port |
| Modem Transmit Data | ModemTX | < | 18 | 2 | > | SCCTX0 | serial port 0 transmit data |

## Signals ##

### Configuration ###
PortSelect : documentation says, when L, the interconnect port connects to serial 3 (modem), and when L, the internal modem may drive the port. This needs to be verified

### Serial Port 0 ###

### Keyboard (serial port 2) ###

### Modem Port (serial port 3) ###

ModemTX : transmit data, 8N1, LSB first. Note that selecting "Modem" in "Dock" alone will assume an external modem connected to the Interconnect Port. To use the internal port, the user must set the mode port in the preferences app.