# T3 Q3 Result: Performance Counters (`myperf`)

Prediction file: `notes/t3-q3.md` (`32e9263`).

- `myperf.elf`: `result: 7e8688f4`, `mcycle 684`, `minstret 140`, `event 1 = 544`, `event 2 = 18`, `events 3..8 = 0`, `cycles=12379 instret=10135`
- `myperf_late.elf` (`-DLATE_FREEZE`, `nop` at `0x800012c0` before `csrw mcountinhibit, s1` at `0x800012c4`): `result: 7e8688f4`, `mcycle 685`, `minstret 141`, `event 1 = 544`, `event 2 = 18`, `events 3..8 = 0`, `cycles=12380 instret=10136`
- Identity holds in both runs: `684 - 140 = 544` and `685 - 141 = 544`.
- Difference from prediction: none.
