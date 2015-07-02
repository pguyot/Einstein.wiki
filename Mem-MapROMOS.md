# NewtonOS part of the ROM

see also: [Newton ROM](MemMapROM)

<table>
  <tr><td width="50%">0x00000000 - 0x0000001F</td><td>[[ARM CPU Interrupt vectors]]</td></tr>
  <tr><td>0x00000020 - 0x000003FF</td><td>Data chunk</td></tr>
  <tr><td>0x00000400 - 0x000007FF</td><td>MMU Table for the first 256k of ROM</td></tr>
  <tr><td>0x00000800 - 0x00001FFF</td><td>???</td></tr>
  <tr><td>0x00002000 - 0x00012FFF</td><td>ARM Jump Tables</td></tr>
  <tr><td>0x00013000 - 0x00015E0B</td><td>ROM Public Jump Table</td></tr>
  <tr><td>0x00015E0C - 0x000183FF</td><td>???</td></tr>
  <tr><td>0x00018400 - 0x000194D7</td><td>ARM Code, mostly boot related</td></tr>
  <tr><td>0x000194D8 - 0x0001955B</td><td>???</td></tr>
  <tr><td>0x0001955C - 0x0001A0EF</td><td>ARM Code (DiagBootStub)</td></tr>
  <tr><td>0x0001A0F0 - 0x0001A24B</td><td>???</td></tr>
  <tr><td>0x0001A24C - 0x0001A617</td><td>ARM Code</td></tr>
  <tr><td>0x0001A618 - 0x00021438</td><td>Unknown Jump Table (into ROM Patch Table)</td></tr>
  <tr><td>0x00021438 - 0x003AE58B</td><td>ARM code</td></tr>
  <tr><td>0x003AE58C - 0x003AEFFF</td><td>???</td></tr>
  <tr><td>0x003AF000 - 0x003AFDA7</td><td>NewtonScript Magic Pointer table</td></tr>
  <tr><td>0x003AFDA8 - 0x006853DB</td><td>NewtonScript routines and programs (gROMSoupData)</td></tr>
  <tr><td>0x006853DC - 0x0071FC4B</td><td>Dictionaries (?)</td></tr>
  <tr><td>0x0071FC4C - 0x00FFFFFF</td><td>???</td></tr>
</table>