# sharp-lr35902

The Sharp LR35902 (SM83), the Game Boy's CPU core, at machine-cycle
granularity, as a Rust crate you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-sharp-lr35902`](https://github.com/emu198x/sharp-lr35902/tree/main/crates/emu198x-sharp-lr35902) | [crates.io](https://crates.io/crates/emu198x-sharp-lr35902) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Game Boy and Game Boy Color machines use it.

## What it models

The SM83 is the CPU inside the Game Boy's system-on-chip. One `tick` advances
one machine cycle, which is four T-cycles and the granularity at which the
chip's bus moves.

- **Instructions:** the unprefixed and CB-prefixed opcode spaces, with the
  bus activity of each machine cycle.
- **Interrupts:** the five-cycle dispatch, `IME` and the one-instruction delay
  after `EI`. The vector is chosen from the mask latched during the dispatch.
- **HALT:** the CPU stops until an interrupt is pending, including the HALT
  bug when `IME` is clear and an interrupt is already pending.
  Straight after `EI`, an interrupt that was already pending returns to the
  HALT.
- **STOP:** the CPU raises a `stopped` flag and skips the second byte unless
  an enabled interrupt is pending. The machine decides what STOP means.
- **Disassembler:** `disassemble` renders one instruction.

The pins are public fields. The CPU drives the address, data and strobe
fields. The machine performs the read or write between ticks, and supplies
`data_in` and the pending-interrupt mask. The crate owns no bus.

It models one SM83. The source does not distinguish revisions of the core or
the Game Boy and Game Boy Color, and I have not checked whether any differ.

## Using it

```rust
use emu198x_sharp_lr35902::Sm83;

let mut cpu = Sm83::new();
cpu.reset_post_bootrom();
cpu.tick();
let (address, read) = (cpu.addr, cpu.rd);
```

The [API documentation](https://docs.rs/emu198x-sharp-lr35902) is on docs.rs.

## How it is checked

Each row is a group of tests. The unit tests sit in the source files, under
[`src/`](https://github.com/emu198x/sharp-lr35902/tree/main/crates/emu198x-sharp-lr35902/src).
The two integration tests are in
[`tests/`](https://github.com/emu198x/sharp-lr35902/tree/main/crates/emu198x-sharp-lr35902/tests).

| Area | Checked against |
|---|---|
| Every opcode, one at a time, with its bus cycles | Adam Tennant's [SM83 single-step test data](https://github.com/adtennant/sm83-test-data), in Tom Harte's format. The tests are ignored unless the corpus is present locally |
| HALT, STOP, EI and DI | The crate's own unit tests, because the corpus leaves them out |
| HALT straight after EI | A unit test of what [SameSuite](https://github.com/LIJI32/SameSuite)'s `ei_delay_halt` expects |
| Disassembler, all 256 opcodes and all 256 CB opcodes | The Isa198x disassembler |
| Interrupt dispatch, the HALT bug | Unit tests that name no source. Source comments cite SameBoy and Blargg's `cpu_instrs` |

No test here compares the crate with a recording from a real Game Boy.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Asharp-lr35902),
where this chip's issues carry the `chip:sharp-lr35902` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

These are places where I don't know that the crate is right.

- **STOP edge cases.** The CPU skips the second byte only when no enabled
  interrupt is pending, following SameBoy. An open issue says the full
  matrix of STOP states, and the timing of STOP entry and return, has not
  been established. It lists IME, pending interrupts, held buttons and KEY1.
  It also says SameBoy itself leaves some STOP-entry timing unverified.
  ([emu198x#132](https://github.com/emu198x/emu198x/issues/132))

## Not modelled

- **Lock-up on illegal opcodes.** The SM83 has eleven unmapped opcodes. The
  source says real hardware would lock up. This crate sets a diagnostic flag
  and carries on with the next instruction.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the Game Boy model and revision, include the
program or register sequence, and say what real hardware does and how you
know: a manual page, a recording, or a test from a suite such as Blargg's
`cpu_instrs` or mooneye.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/sharp-lr35902/blob/main/crates/emu198x-sharp-lr35902/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
