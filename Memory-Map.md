# Newton OS 2.1 Physical Memory Map

see also: [[Mem Map Virtual]] for MMU table info


<table>
  <tr><td>0x00000000<br>8MB<br>0x007FFFFF</td><td>ROM image (see: [[Mem MapROM]] and [[Mem MapROMOS]])</td></tr>
  <tr><td>0x00800000<br>8MB<br>0x00FFFFFF</td><td>(Einstein ROM Extension)</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x02000000<br>4MB<br>0x023FFFFF</td><td>1st Flash Memory Bank</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x04000000<br>4MB<br>0x043FFFFF</td><td>RAM (see: [[Mem MapRAM]])</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x0F000000<br>?MB<br>0x0FFFFFFF</td><td>Hardware registers (See: [[Mem MapIO]])</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x10000000<br>4MB<br>0x103FFFFF</td><td>2nd Flash Memory Bank</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x30000000</td><td>PCMCIA Card 0 Base (See: [[MemPCMCIA]])</td></tr>
  <tr><td>0x40000000</td><td>PCMCIA Card 1 Base (See: [[MemPCMCIA]])</td></tr>
</table>