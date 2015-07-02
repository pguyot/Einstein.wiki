# IO Memory Map

see also: [[Memory Map|Memory Map]]

This is not very detailed and not very much sorted at all. Please update.

Physical Map:
<table>
<tr><td>0x0F001000</td><td>04RAMSize<br>(First I/O address)</td></tr>
<tr><td>0x0F086C00</td><td>Start of DMA Controller</td></tr>
<tr><td>0x0F08FC00</td><td>DMA Channel 1 Base<br>DMA assignment register</td></tr>
<tr><td>0x0F090000</td><td>DMA Channel 2 Base</tr>
<tr><td>0x0F098000</td><td>DMA Enable/Status Register</tr>
<tr><td>0x0F098400</td><td>DMA Disable Register</tr>
<tr><td>0x0F098800</td><td>DMA Word Status Register</tr>
<tr><td>0x0F110000</td><td>External interrupt mask</td></tr>
<tr><td>0x0F110400</td><td>High Speed Clock (value: 0x90)</td></tr>
<tr><td>0x0F111400</td><td>???</td></tr>
<tr><td>0x0F180400</td><td>???</td></tr>
<tr><td>0x0F181000</td><td>Real Time Clock / Calendar register (seconds)</td></tr>
<tr><td>0x0F181400</td><td>Alarm Time</td></tr>
<tr><td>0x0F181800</td><td>GPIO timer ("Ticks")</td></tr>
<tr><td>0x0F182000</td><td>GPIO timer match register (FIQTimer)</td></tr>
<tr><td>0x0F182400</td><td>GPIO timer match register (IRQTimer)</td></tr>
<tr><td>0x0F182800</td><td>GPIO timer match register (Timer)</td></tr>
<tr><td>0x0F182C00</td><td>GPIO timer match register (Scheduler)</td></tr>
<tr><td>0x0F183000</td><td>GPIO IR - pending interrupts</td></tr>
<tr><td>0x0F183400</td><td>GPIO - interrupt control register</td></tr>
<tr><td>0x0F183800</td><td>GPIO - interrupt clear (write bitmask to clear interrupts)</td></tr>
<tr><td>0x0F183C00</td><td>FIQMaskReg</td></tr>
<tr><td>0x0F184000</td><td>Interrupt Enable/Disable register 1</td></tr>
<tr><td>0x0F184400</td><td>Interrupt Enable/Disable register 2</td></tr>
<tr><td>0x0F184800</td><td>Interrupt Enable/Disable register 3</td></tr>
<tr><td>0x0F184C00</td><td>???</td></tr>
<tr><td>0x0F185000</td><td>???</td></tr>
<tr><td>0x0F18C000</td><td>GPIO_RReg</td></tr>
<tr><td>0x0F18C400</td><td>GPIO_EReg</td></tr>
<tr><td>0x0F18C800</td><td>GPIO_CReg</td></tr>
<tr><td>0x0F18CC00</td><td>???</td></tr>
<tr><td>0x0F18D000</td><td>???</td></tr>
<tr><td>0x0F18D400</td><td>GPIO PCMCIA card related (door lock switch?)</td></tr>
<tr><td>0x0F18D800</td><td>???</td></tr>
<tr><td>0x0F18DC00</td><td>GPIO pullups</td></tr>
<tr><td>0x0F18E000</td><td>GPIO polarity</td></tr>
<tr><td>0x0F18E800</td><td>Accessed by EarlyIOPowerOn</td></tr>
<tr><td>0x0F18EC00</td><td>Accessed by EarlyIOPowerOn</td></tr>
<tr><td>0x0F1C0000</td><td>Voyager external serial port base</td></tr>
<tr><td>0x0F1C4400</td><td>Geo Port Status</td></tr>
<tr><td>0x0F1C6000</td><td>Geo Port Write Byte</td></tr>
<tr><td>0x0F1C6700</td><td>Geo Port Read Byte</td></tr>
<tr><td>0x0F1D0000</td><td>Voyager infrared serial port base</td></tr>
<tr><td>0x0F1E0000</td><td>Voyager digitizer serial port base</td></tr>
<tr><td>0x0F1F0000</td><td>Voyager modem serial port base</td></tr>
<tr><td>0x0F240000</td><td>External data abort register 1</td></tr>
<tr><td>0x0F240400</td><td>External data abort register 2</td></tr>
<tr><td>0x0F240800</td><td>External data abort register 3</td></tr>
<tr><td>0x0F241000</td><td>Bank control register<br>
FFFFFFFF -> 0x000<br>
FFFF0000 -> 0x200<br>
0000FFFF -> 0x300<br>
FF000000 -> 0x400<br>
0000FF00 -> 0x500<br>
</td></tr>
<tr><td>0x0F241800</td><td>???</td></tr>
<tr><td>0x0F242400</td><td>???</td></tr>
<tr><td>0x0F243000</td><td>ROM serial chip?</td></tr>
<tr><td>0x0F247000</td><td>???</td></tr>
<tr><td>0x0F280000</td><td>???</td></tr>
<tr><td>0x0F280400</td><td>???</td></tr>
<tr><td>0x0F283000</td><td>???</td></tr>
<tr><td>0x0F284000</td><td>???</td></tr>

</table>