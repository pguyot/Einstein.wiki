# PCMCIA Memory Map

see also: [[Memory Map]]

PCMCIA Port 0 starts at `0x30000000`
PCMCIA Port 1 starts at `0x40000000` 

| Offset        | Content |
| ------------- | ------- |
| `+0x00000000` | PCMCIA Attributes |
| `+0x04000000` | PCMCIA I/O Space |
| `+0x08000000` | PCMCIA Memory Space |
| `+0x0C000000` | PCMCIA Control |


Control Register Map at `+0x0C000000`:

| Offset | Bits | Content |
| ------ | ---- | ------- |
| `+0x0000` | | Register 0000 |
| `+0x0400` | | Interrupt Control Register |
| `+0x1C00` | | PCMCIA Pin I/O |
|           | `0x0001` | BVD1, -STSCHG, -PDIAG |
|           | `0x0002` | BVD2, -SPKR, -DASP |
| `+0x4400` | | Register 4400 |
