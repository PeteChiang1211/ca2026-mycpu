# T3 Q2 Result: Tick Divisor (`TICK_DIVISOR = 17`)

Prediction file: `notes/t3-q2.md` (`32e9263`). Run stamp: `pred=T3.Q2@32e926334c`.

- `irqtrap` (`TICK_DIVISOR=1`): `checksum: 88080046`, `perf: 6 of 8 ticks landed in the checksum`, `cycles=35528 instret=31550`
- `irqtrap` (`TICK_DIVISOR=17`): `checksum: 88080046`, `perf: 1 of 8 ticks landed in the checksum`, `cycles=208227 instret=156253`
- Delta: `+172699` cycles = `+124703` (spin-wait in `while (ticks < 6)`) + `+24000` (WFI 1: `1485 -> 25485`) + `+23996` (WFI 2: `1465 -> 25461`).
- `perf` (`D=1` and `D=17`): identical (`mcycle 3552`, `minstret 1410`, `event 1 = 2142`, `event 2 = 128`, `events 3..8 = 0`, `cycles=17028 instret=12846`).
- `cosim-programs TICK_DIVISOR=17`: 16/16 PASS (`irqtrap`: `156261 records in 208227 cycles (51966 without a record)`).
- Difference from prediction: none (`208227` cycles and `1 of 8 ticks` matched exactly).
