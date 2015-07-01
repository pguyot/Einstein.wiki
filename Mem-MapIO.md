# IO Memory Map

see also: [[Memory Map|Memory Map]]

This is not very detailed and not very much sorted at all. Please update.

Physical Map:
<table>
<tr><td>0x0F001000</td><td>04RAMSize<br>(First I/O address)</td></tr>
<tr><td>0x0F086C00</td><td>Start of DMA Controller</td></tr>
<tr><td>0x0F110000</td><td>Power Supply Control</td></tr>
<tr><td>0x0F110400</td><td>High Speed Clock</td></tr>
<tr><td>0x0F181000</td><td>Real Time Clock</td></tr>
<tr><td>0x0F181400</td><td>Alarm Time</td></tr>
<tr><td>0x0F181800</td><td>GPIO Timer</td></tr>
<tr><td>0x0F182000</td><td>GPIO Timer 0</td></tr>
<tr><td>0x0F182400</td><td>GPIO Timer 1</td></tr>
<tr><td>0x0F182800</td><td>GPIO Timer 2</td></tr>
<tr><td>0x0F182C00</td><td>GPIO Timer 3</td></tr>
<tr><td>0x0F183000</td><td>GPIO IR - pending interrupts</td></tr>
<tr><td>0x0F183800</td><td>GPIO IACK - acknowledge interrupt</td></tr>
<tr><td>0x0F18DC00</td><td>GPIO pullups</td></tr>
<tr><td>0x0F18E000</td><td>GPIO polarity</td></tr>
<tr><td>0x0F18E800</td><td>GPIO direction</td></tr>
<tr><td>0x0F18E800</td><td>GPIO data</td></tr>
<tr><td>0x0F1C0000</td><td>external serial port base</td></tr>
<tr><td>0x0F1C4400</td><td>Geo Port Status</td></tr>
<tr><td>0x0F1C6000</td><td>Geo Port Write Byte</td></tr>
<tr><td>0x0F1C6700</td><td>Geo Port Read Byte</td></tr>
<tr><td>0x0F1D0000</td><td>infrared serial port base</td></tr>
<tr><td>0x0F1E0000</td><td>digitizer serial port base</td></tr>
<tr><td>0x0F1E0000</td><td>modem serial port base</td></tr>
</table>