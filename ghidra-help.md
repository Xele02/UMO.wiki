Tips for ghidra weird reverse code or bugs

# Float comparison error

Asm :
```asm
013905bc c0 8a b5 ee     vcmpe.f32  s16,#0
013905c0 00 50 a0 e1     cpy        r5,r0
013905c4 10 fa f1 ee     vmrs       apsr,fpscr
013905c8 05 00 00 da     ble        LAB_013905e4
```

Ghidra C code :
```c
if (animTime < 0.0) {
```

Marked as < instead of <= (ble)