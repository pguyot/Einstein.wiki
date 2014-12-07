# Newton OS 2.1 Physical Memory Map

see also: [[Mem Map Virtual|Virtual Memory Map]]


<table>
  <tr><td>`00000000`<br>8MB<br>`007fffff`</td><td>[OS ROM](MemMapROM)</td></tr>
  <tr><td>`00800000`<br>8MB<br>`00ffffff`</td><td>(Einstein ROM Extension)</td></tr>
  <tr><td>...</td></tr>
  <tr><td>`02000000`<br>4MB<br>`023fffff`</td><td>[[Mem Map Flash|1st Flash Memory Bank]]</td></tr>
  <tr><td>...</td></tr>
  <tr><td>`04000000`<br>4MB<br>`043fffff`</td><td>[RAM (physical)](MemMapRAM)</td></tr>
  <tr><td>...</td></tr>
  <tr><td>`0f000000`<br>?MB<br>`0fffffff`</td><td>[Hardware I/O Registers](MemMapIO)</td></tr>
  <tr><td>...</td></tr>
  <tr><td>`10000000`<br>4MB<br>`103fffff`</td><td>[[Mem Map Flash|2nd Flash Memory Bank]]</td></tr>
  <tr><td>...</td></tr>
  <tr><td>`30000000`</td><td>[PCMCIA Card 0 Base](MemPCMCIA)</td></tr>
  <tr><td>`40000000`</td><td>[PCMCIA Card 1 Base](MemPCMCIA)</td></tr>
</table>