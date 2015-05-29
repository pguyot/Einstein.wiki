# Physical RAM Map

see also: see also: [[Memory Map|Memory Map]]

The RAM will be mapped to various places in virtual memory using the MMU lookup table.

Physical Map:

<table>
<tr><td>0x04000000</td><td>1st level MMU table (16 KB)</td></tr>
<tr><td>0x04004000</td><td>Start of Super Stack in Physical Memory, Virtual Address: 0x0C000000</td></tr>
<tr><td>0x043C0000<br>0x043FFFFF</td><td>Physical Video RAM: 320 x 480 / 2 = 76,800 bytes</td></tr>
<table>
