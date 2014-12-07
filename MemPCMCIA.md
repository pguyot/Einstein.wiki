# PCMCIA Memory Map

see also: [[Memory Map|Newton OS 2.1 Physical Memory Map]]

PCMCIA Port 0 starts at `30000000`, Port 1 starts at `40000000`. 

<table>
  <tr><td>`x0000000`</td><td>PCMCIA Attributes</td></tr>
  <tr><td>`x4000000`</td><td>PCMCIA I/O Space</td></tr>
  <tr><td>`x8000000`</td><td>PCMCIA Memory Space</td></tr>
  <tr><td>`xc000000`</td><td>PCMCIA Control</td></tr>
</table>

Control Register Map:
|| `xc000000` || Register 0000 ||
|| `xc000400` || Interrupt Control Register ||
|| `xc001c00` || PCMCI Pin I/O ||
|| || `0001` BVD1, -STSCHG, -PDIAG ||
|| || `0002` BVD2, -SPKR, -DASP ||
|| || ... ||
|| ... || ||
|| `xc004400` || Register 4400 ||