<p align="center">
  <a href="https://github.com/CopperlineHQ/Copperline"><img
    src="https://raw.githubusercontent.com/CopperlineHQ/Copperline/main/assets/brand/copperline-logo.png"
    alt="Copperline" width="480"></a>
</p>

<p align="center">
  <a href="https://copperline.dev/">Website</a> |
  <a href="https://copperline.dev/try/">Run it in your browser</a> |
  <a href="https://discord.gg/HDTjt3tYAC">Discord</a> |
  <a href="https://www.patreon.com/cw/Copperline">Patreon</a>
</p>

<p align="center">
  <a href="https://copperline.dev/try/"><img
    src="https://raw.githubusercontent.com/CopperlineHQ/.github/main/profile/copperline-1084.png"
    alt="Lotus Turbo Challenge 2 running in Copperline's 1084 monitor bezel"
    width="720"></a>
</p>

Copperline is an Amiga emulator written in Rust: cycle-driven, covering
OCS, ECS, and AGA, with machine profiles from the A500 to the A4000,
CDTV, and CD32. It boots out of the box with no ROMs required, runs on
the desktop and in the browser, and comes with a debugger, a control
protocol for scripting, and headless deterministic runs for testing.
Everything lives in the main repository:

## [Copperline](https://github.com/CopperlineHQ/Copperline) -- the emulator

The main event. Start here for releases, documentation, issues, and the
source. The [website](https://copperline.dev/) has user guides and a
[browser build](https://copperline.dev/try/) you can try without
installing anything.

## The supporting cast

Pieces of Copperline that grew into libraries of their own. Each was
written for the emulator but stands alone, in pure safe Rust:

- **[Coppersynth](https://github.com/CopperlineHQ/Coppersynth)** -- a
  General MIDI sound module with the habits of a Roland Sound Canvas: a
  sixteen-part SoundFont synthesizer with an MT-32 translation layer in
  front. Copperline's built-in MIDI output.
- **[mt32-rs](https://github.com/CopperlineHQ/mt32-rs)** -- Roland
  MT-32 sound module emulation, a port of Munt's synthesis engine that
  renders bit-identically to the original. For when you have the real
  ROMs and want the real thing.
- **[FluxBridge](https://github.com/CopperlineHQ/FluxBridge)** -- use a
  real floppy drive as an emulated machine's drive, over Greaseweazle
  and friends. The emulator asks for tracks; FluxBridge hands back
  decoded MFM revolutions.
- **[retro32-term](https://github.com/CopperlineHQ/retro32-term)** -- an
  Amiga ANSI terminal emulator on a bootable floppy, built for dialling
  BBSes from Copperline's browser build (or any Amiga with a serial
  connection).
- **[copperline.github.io](https://github.com/CopperlineHQ/copperline.github.io)**
  -- the source for [copperline.dev](https://copperline.dev/).

## Get involved

The [Discord](https://discord.gg/HDTjt3tYAC) is where development, bug
hunting, and general Amiga talk happen -- bug reports are welcome there
or on the [issue tracker](https://github.com/CopperlineHQ/Copperline/issues).
If Copperline is useful to you and you would like to support its
development, there is a [Patreon](https://www.patreon.com/cw/Copperline).
