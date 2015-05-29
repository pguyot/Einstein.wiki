# PCMCIA Memory Map

see also: [[Memory Map]]

PCMCIA Port 0 starts at 0x30000000, Port 1 starts at 0x40000000. 

<table>
  <tr><td>+0x00000000</td><td>PCMCIA Attributes</td></tr>
  <tr><td>+0x04000000</td><td>PCMCIA I/O Space</td></tr>
  <tr><td>+0x08000000</td><td>PCMCIA Memory Space</td></tr>
  <tr><td>+0x0C000000</td><td>PCMCIA Control</td></tr>
</table>

Control Register Map:

<table>
  <tr><td>+x0C000000</td><td></td><td>Register 0000</td></tr>
  <tr><td>+x0C000400</td><td></td><td>Interrupt Control Register</td></tr>
  <tr><td>+x0C001C00</td><td></td><td> PCMCI Pin I/O</td></tr>
  <tr><td></td><td>`0001` BVD1, -STSCHG, -PDIAG</td><td></td></tr>
  <tr><td></td><td>`0002` BVD2, -SPKR, -DASP</td><td></td></tr>
  <tr><td></td><td>...</td><td></td></tr>
  <tr><td></td><td>...</td><td></td></tr>
  <tr><td>+0x0C004400</td><td></td><td>Register 4400</td></tr>
</table>