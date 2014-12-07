# NewtonOS part of the ROM

see also: [Newton ROM](MemMapROM)

<table>
  <tr><td>`00000000`</td><td>ARM Interrupt vectors</td></tr>
  <tr><td>`00000020`</td><td>Data</td></tr>
  <tr><td>`00000400`</td><td>MMU Table for the first 256k of ROM</td></tr>
  <tr><td>`00000800`</td><td>end of MMU Table</td></tr>
  <tr><td>`00002000`</td><td>ARM Jump Tables</td></tr>
  <tr><td>`00021438`</td><td>ARM assembler code routines</td></tr>
  <tr><td>`003AF000`</td><td>NewtonScript Magic Pointer table</td></tr>
  <tr><td>`003AFDA8`</td><td>NewtonScript routines and programs</td></tr>
  <tr><td>`006853DC`<br>`0071FC48`</td><td>Dictionaries</td></tr>
</table>