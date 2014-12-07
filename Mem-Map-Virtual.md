# Virtual Memory Map

see also: [[Memory Map|Newton OS 2.1 Physical Memory Map]]

<table>
  <tr><td>`00000000`</td><td>ROM at `00000000`, Domain 0 (unless patched!)</td></tr>
  <tr><td>`00800000` <br> `00f00000`</td><td>ROM Extension at `00800000`, Domain 0</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`01800000` <br>  `0180ffff`</td><td>at `00013000`, Domain 0</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`01a00000` <br>  `01c1ffff`</td><td>ROM Jump Tables at `00002000`, Domain 0, may get patched, sparse use</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`01d80000` <br>  `01d9ffff`</td><td>Magic Pointer Table at `003af000`, Domain 0, may get patched, sparse use</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`01e00000` <br>  `01efffff`</td><td>REx Jump Table at `007ee000`, Domain 0, may get patched, sparse use</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`03500000` <br> `03cfffff`</td><td>Mirror of ROM at `00000000`, rw/ro, Domain 0</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`04000000` <br> `040fffff`</td><td>Mirror of ROM start at `00000000`, rw/ro, Domain 0</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`05000000` <br> `051fffff`</td><td>Mirror of first half of Flash Bank 1 at `02000000`, rw/rw, Domain 0</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`0c000000` <br> `0c000fff`</td><td>RAM, 1k rw/na blocks, Domain 0</td></tr>
  <tr><td></td><td>`0c000400`: Kernel Stack, maps to `04004000`</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`0c002000` <br> `0c008fff`</td><td>RAM, 1k rw/na blocks, Domain 0</td></tr>
  <tr><td></td><td>`0c002c00`: IRQ Stack</td></tr>
  <tr><td></td><td>`0c003400`: FIQ Stack</td></tr>
  <tr><td></td><td>`0c004000`: svc Stack</td></tr>
  <tr><td></td><td>`0c004c00`: Abort Stack</td></tr>
  <tr><td></td><td>`0c006000`: Undef Stack</td></tr>
  <tr><td></td><td>`0c007400`: User Stack</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`0c100000` <br> `0c125fff`</td><td>RAM, rw/rw, Domain 2</td></tr>
  <tr><td></td><td>`0c100000`: Kernel Domain Heap Base</td></tr>
  <tr><td></td><td>`0c100800`: gKernelArea, Kernel Globals Base (end = 0c107e14), many symbols available here!</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`0c200000` <br> `0c205fff`</td><td>RAM, rw/rw, Domain 3</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`0c310000` <br> `0c328fff`</td><td>RAM, rw/rw, Domain 3, only 1k or 2k blocks</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`0c600000` <br> `0c675fff`</td><td>RAM, rw/rw, Domain 0</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`0c984000` <br> `0c984fff`</td><td>RAM, rw/rw, Domain 0, 2k block</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`0ca6b000` <br> `0ca8ffff`</td><td>RAM, rw/rw, Domain 0</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`0cc79000` <br> `0ccedfff`</td><td>RAM, rw/rw, Domain 0</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`0cd58000` <br> `0cdfefff`</td><td>RAM, rw/rw, Domain 0</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`0ce17000` <br> `0ce17fff`</td><td>RAM, rw/rw, Domain 0, 1k</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`0ce30000` <br> `0ce30fff`</td><td>RAM, rw/rw, Domain 0, 1k</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`0f000000` <br> `2fffffff`</td><td>hardware registers, maps to self, rw/rw, Domain 0</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`30000000`</td><td>Flash Memory Bank 1 at `02000000`, rw/ro, Domain 0</td></tr>
  <tr><td>`30400000` <br> `30700000`</td><td>Flash Memory Bank 2 at `10000000`, rw/ro, Domain 0</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`34000000`</td><td>Flash Memory Bank 1 at `02000000`, rw/rw, Domain 0</td></tr>
  <tr><td>`34400000` <br> `34700000`</td><td>Flash Memory Bank 2 at `10000000`, rw/rw, Domain 0</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`60000000`</td><td>This area seems to be mapping Flash content into RAM (packages, large binaries, etc.)</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`9c000000` <br> `9fffffff`</td><td>maps to PCMCIA Control 0 at `3c000000`, rw/rw, Domain 1</td></tr>
  <tr><td>...</td><td></td></tr>
  <tr><td>`ac000000` <br> `afffffff`</td><td>maps to PCMCIA Control 1 at `4c000000`, rw/rw, Domain 1</td></tr>
</table>

End of MMU table. A physical device would have additional mappings for the virtual Screen Memory at `e0000000` and maybe others. If a ROM patch was applied, many entries in this table would be quite different.