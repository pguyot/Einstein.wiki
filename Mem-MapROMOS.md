# NewtonOS part of the ROM

see also: [Newton ROM](MemMapROM)

<table>
  <tr><td>0x00000000<br>0x0000001C</td><td>ARM Interrupt vectors</td></tr>
  <tr><td>0x00000020</td><td>Data</td></tr>
  <tr><td>0x00000400</td><td>MMU Table for the first 256k of ROM</td></tr>
  <tr><td>0x00000800</td><td>end of MMU Table</td></tr>
  <tr><td>0x00002000</td><td>ARM Jump Tables</td></tr>
  <tr><td>0x00013000<br>0x00015E0C</td><td>ROM Public Jump Table</td></tr>
  <tr><td>0x0001A618<br>0x00021438</td><td>Unknown Jump Table (into ROM Patch Table)</td></tr>
  <tr><td>0x00021438</td><td>ARM assembler code routines</td></tr>
  <tr><td>0x003AF000</td><td>NewtonScript Magic Pointer table</td></tr>
  <tr><td>0x003AFDA8</td><td>NewtonScript routines and programs</td></tr>
  <tr><td>0x006853DC<br>0x0071FC48</td><td>Dictionaries</td></tr>
</table>