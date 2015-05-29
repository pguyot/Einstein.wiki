# Newton OS 2.1 Physical Memory Map

see also: [[Mem Map Virtual]]


<table>
  <tr><td>0x00000000<br>8MB<br>0x007FFFFF</td><td>[OS ROM](MemMapROM)</td></tr>
  <tr><td>0x00800000<br>8MB<br>0x00FFFFFF</td><td>(Einstein ROM Extension)</td></tr>
  <tr><td>...</td></tr>
  <tr><td>0x02000000<br>4MB<br>0x023FFFFF</td><td>[[Mem Map Flash|1st Flash Memory Bank]]</td></tr>
  <tr><td>...</td></tr>
  <tr><td>0x04000000<br>4MB<br>0x043FFFFF</td><td>[RAM (physical)](MemMapRAM)</td></tr>
  <tr><td>...</td></tr>
  <tr><td>0x0f000000<br>?MB<br>0x0FFFFFFF</td><td>[Hardware I/O Registers](MemMapIO)</td></tr>
  <tr><td>...</td></tr>
  <tr><td>0x10000000<br>4MB<br>0x103FFFFF</td><td>[[Mem Map Flash|2nd Flash Memory Bank]]</td></tr>
  <tr><td>...</td></tr>
  <tr><td>0x30000000</td><td>[PCMCIA Card 0 Base](MemPCMCIA)</td></tr>
  <tr><td>0x40000000</td><td>[PCMCIA Card 1 Base](MemPCMCIA)</td></tr>
</table>