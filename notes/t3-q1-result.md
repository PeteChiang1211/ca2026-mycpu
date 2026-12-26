# T3 Q1 Result: Where Does the Timer Land (`irqdiv`)

Prediction file: `notes/t3-q1.md` (`32e9263`).

- `checksum: 956f2757`, `ticks: 6`, `wfi: 2 more ticks, woken at least twice`, `mie: 00000000, mip.MTIP: 1, bad causes: 0`
- `perf: 6 of 8 ticks landed in the checksum`
- `cycles=10330 instret=5449` (`cycles - instret = 4881`)
- Ticks 1-6 `mtimecmp` writes: `0xcc` (204), `0x189` (393), `0x246` (582), `0x303` (771), `0x3c0` (960), `0x47d` (1149); trap cycles: `205, 394, 583, 772, 961, 1150`
- All 6 ticks preempted `divu a3,a5,a4` at `0x8000023c` (`prev: idle 34` -> 34 cycles lost; after `mret`: `idle 34` + retire -> 35 cycles to complete).
- Confirmed `a4` after `addi a4,a4,1` for T1-T3: `0x14` (i=2), `0x16` (i=4), `0x18` (i=6).
- WFI ticks: `mtimecmp` `0x19e6` (6630) -> T7 at cycle `6633` (`pc=0x800002e0`, `idle 134`); `0x1aa2` (6818) -> T8 at cycle `6821` (`pc=0x800002e0`, `idle 115`).
- Difference from prediction: none.
