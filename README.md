# sony-s-dsp

The Sony S-DSP, the Super Nintendo's sound generator, as a Rust crate you can
use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-sony-s-dsp`](https://github.com/emu198x/sony-s-dsp/tree/main/crates/emu198x-sony-s-dsp) | [crates.io](https://crates.io/crates/emu198x-sony-s-dsp) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The SNES machine uses it.

## What it models

The crate models the S-DSP and the 64 KB of audio RAM it sits beside.

- **Voices:** eight voices playing BRR samples, each with Gaussian
  interpolation, an ADSR or GAIN envelope, optional noise and pitch
  modulation, and stereo volume.
- **Echo:** an echo unit with an eight-tap FIR filter, keeping its delay line
  in the audio RAM.
- **Output:** 32 kHz stereo, as pairs of `i16`.
- **Registers:** the 128 registers the SPC700 reaches through `$F2` and `$F3`.

The DSP does one sample's work in 32 steps, and one step takes as long as one
SPC700 cycle. The host calls `tick()` once per SPC700 cycle. Each step does
the work the hardware does on that step, so a register written between ticks
lands when the hardware would see it.

The DSP owns the audio RAM. The host routes the SPC700's bus cycles to it
between ticks. The SPC700, the IPL ROM and the `$F0` to `$FF` registers belong
to the host.

It models one S-DSP. The source does not distinguish chip revisions, and I
have not checked whether any revision behaves differently.

## Using it

```rust
use emu198x_sony_s_dsp::{SDsp, STEPS_PER_SAMPLE};

let mut dsp = SDsp::new();
dsp.write(0x0C, 0x7F); // MVOLL: left main volume

for _ in 0..u32::from(STEPS_PER_SAMPLE) * 64 {
    dsp.tick(); // one SPC700 cycle
}

let samples: Vec<(i16, i16)> = dsp.take_samples();
```

The [API documentation](https://docs.rs/emu198x-sony-s-dsp) is on docs.rs.

## How it is checked

The main check is a differential test against the DSP in
[ares](https://github.com/ares-emulator/ares), an implementation and not a
measurement of hardware. The harness in
[`tests/oracle/`](https://github.com/emu198x/sony-s-dsp/tree/main/crates/emu198x-sony-s-dsp/tests/oracle)
compiles ares's own DSP source and its 32-step schedule. Each scripted case
sets audio RAM and writes registers at exact steps. The test compares a
running hash of all 128 registers after every step, each sample as it
appears, and a hash of the audio RAM at the end. The ares output is stored
in the repository.

| Area | Checked against |
|---|---|
| ADSR, GAIN modes, BRR looping, echo and FIR, key-on and key-off timing, pitch modulation and noise, soft reset and mute, and three randomised cases | ares's DSP, in ten scripted cases |
| The Gaussian table | ares's formula for it. A test checks the two agree, and the source says bsnes carries the same 512 numbers |
| Host-facing behaviour: sample rate, power-on, key-on, ENDX, echo writes, snapshots | Unit tests in `src/tests.rs`, which name no source |

No test here compares the crate with a recording from a real SNES.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Asony-s-dsp),
where this chip's issues carry the `chip:sony-s-dsp` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

Nothing is recorded as uncertain.

## Not modelled

- **The write-ignore on addresses with bit 7 set.** On hardware, a write to
  such an address does nothing. The crate masks the address to seven bits,
  so the host has to drop those writes. The source says the host is the one
  that sees that bit.
- **The CPU side of the audio module.** The IPL ROM and the `$F0` to `$FF`
  registers are the host's.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the console model and revision, include the
program or register sequence, and say what real hardware does and how you
know: a manual page, a recording, or a test ROM.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/sony-s-dsp/blob/main/crates/emu198x-sony-s-dsp/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later. The model follows the DSP in ares, which is
ISC-licensed, by Near and the ares team.
