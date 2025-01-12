# Virtual Memory Map

see also: [[Memory Map]]

The kernel allocates memory according to the `g4MegDomainTable` for 4MB RAM machines:
| tag | address | size | frames | handles | flags | size |
| --- | ------- | ---- | ------ | ------- | ----- | ---- |
| `krnl` | 0x0C100000 | 0x00100000 | 0x00000000 | 0x00000000 | 0x00 | 1MB kernel variables & heap |
| `kstk` | 0x0C200000 | 0x00400000 | 0x00100000 | 0x00000000 | 0x04 | 4MB kernel stacks |
| `user` | 0x0C600000 | 0x01000000 | 0x00380000 | 0x00200000 | 0x04 | 16MB user heaps |
| `prot` | 0x0D600000 | 0x00800000 | 0x00100000 | 0x00000000 | 0x07 | 8MB protected packages |
| `rams` | 0x0DE00000 | 0x00800000 | 0x00000000 | 0xFFFFFFFF | 0x27 | 8MB ram store |
| `romc` | 0x60000000 | 0x08000000 | 0x00000000 | 0x00000000 | 0x06 | 128MB ROM (map packages from Flash?) |
| `ccl0` | 0x70000000 | 0x20000000 | 0x00000000 | 0x00000000 | 0x00 | PCMCIA related |
| `csk0` | 0x90000000 | 0x40000000 | 0x00000000 | 0x00000000 | 0x00 | 4 PCMCIA ports |
| `LicD` | 0xE0000000 | 0x08000000 | 0x00000000 | 0x00000000 | 0x00 | Licensee Domain |

MMU Table Dump:

<table>
  <tr><td>0x00000000</td><td>ROM at 0x00000000, Domain 0 (unless patched!) (see also [[Mem MapROM]] and [[Mem MapROMOS]]</td></tr>
  <tr><td>0x00800000<br>0x00F00000</td><td>ROM Extension at 0x00800000, Domain 0</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x01800000<br>0x0180FFFF</td><td>at 0x00013000, Domain 0</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x01A00000<br>0x01C1FFFF</td><td>ROM Jump Tables at 0x00002000, Domain 0, may get patched, sparse use</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x01D80000<br>0x01D9FFFF</td><td>Magic Pointer Table at 0x003AF000, Domain 0, may get patched, sparse use</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x01E00000<br>0x01EFFFFF</td><td>REx Jump Table at 0x007EE000, Domain 0, may get patched, sparse use</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x03500000<br>0x03CFFFFF</td><td>Mirror of ROM at 0x00000000, rw/ro, Domain 0</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x04000000<br>0x040FFFFF</td><td>Mirror of ROM start at 0x00000000, rw/ro, Domain 0</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x05000000<br>0x051FFFFF</td><td>Mirror of first half of Flash Bank 1 at 0x02000000, rw/rw, Domain 0</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x0C000000<br>0x0C000FFF</td><td>RAM, 1k rw/na blocks, Domain 0</td></tr>
  <tr><td>0x0C000400</td><td>Kernel Stack, maps to 0x04004000</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x0C002000<br>0x0C008FFF</td><td>RAM, 1k rw/na blocks, Domain 0</td></tr>
  <tr><td></td><td>0x0C002C00: IRQ Stack</td></tr>
  <tr><td></td><td>0x0C003400: FIQ Stack</td></tr>
  <tr><td></td><td>0x0C004000: svc Stack</td></tr>
  <tr><td></td><td>0x0C004C00: Abort Stack</td></tr>
  <tr><td></td><td>0x0C006000: Undef Stack</td></tr>
  <tr><td></td><td>0x0C007400: User Stack</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x0C100000<br>0x0C125FFF</td><td>RAM, rw/rw, Domain 2</td></tr>
  <tr><td></td><td>0x0C100000: Kernel Domain Heap Base</td></tr>
  <tr><td></td><td>0x0C100800: gKernelArea, Kernel Globals Base (end = 0x0C107E14), many symbols available here! See: [[Mem Map Kernel Area]]</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x0C200000<br>0x0C205FFF</td><td>RAM, rw/rw, Domain 3</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x0C310000<br>0x0C328FFF</td><td>RAM, rw/rw, Domain 3, only 1k or 2k blocks</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x0C600000<br>0x0C675FFF</td><td>RAM, rw/rw, Domain 0</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x0C984000<br>0x0C984FFF</td><td>RAM, rw/rw, Domain 0, 2k block</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x0CA6b000<br>0x0CA8FFFF</td><td>RAM, rw/rw, Domain 0, OS Screen Memory?</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x0CC79000<br>0x0CCEDFFF</td><td>RAM, rw/rw, Domain 0</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x0CD58000<br>0x0CDFEFFF</td><td>RAM, rw/rw, Domain 0</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x0CE17000<br>0x0CE17FFF</td><td>RAM, rw/rw, Domain 0, 1k</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x0CE30000<br>0x0CE30FFF</td><td>RAM, rw/rw, Domain 0, 1k</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x0F000000<br>0x0FFFFFFF</td><td>hardware registers, maps to self, rw/rw, Domain 0 (see also: [[Mem MapIO]]</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x10000000<br>0x1FFFFFFF</td><td>16MB ROM/Flash marked I/O on the ROM board, can hold ROM extensions in ROM or supports NAND Flash</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x30000000</td><td>Flash Memory Bank 1 at 0x02000000, rw/ro, Domain 0</td></tr>
  <tr><td>0x30400000 <br>0x30700000</td><td>Flash Memory Bank 2 at 0x10000000, rw/ro, Domain 0</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x34000000</td><td>Flash Memory Bank 1 at 0x02000000, rw/rw, Domain 0</td></tr>
  <tr><td>0x34400000<br>0x34700000</td><td>Flash Memory Bank 2 at 0x10000000, rw/rw, Domain 0</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x60000000</td><td>This area seems to be mapping Flash content into RAM (packages, large binaries, etc.)</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0x9C000000<br>0x9FFFFFFF</td><td>maps to PCMCIA Control 0 at 0x3C000000, rw/rw, Domain 1</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>0xAC000000<br>0xAFFFFFFF</td><td>maps to PCMCIA Control 1 at 0x4C000000, rw/rw, Domain 1</td></tr>
</table>

End of MMU table. A physical device would have additional mappings for the virtual Screen Memory at 0xE0000000 and maybe others. If a ROM patch was applied, many entries in this table would be quite different.