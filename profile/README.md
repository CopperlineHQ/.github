<p align="center">
  <a href="https://github.com/CopperlineHQ/Copperline"><img
    src="https://raw.githubusercontent.com/CopperlineHQ/Copperline/main/assets/brand/copperline-logo.png"
    alt="Copperline" width="480"></a>
</p>

<p align="center">
  <a href="https://copperline.dev/">Website</a> |
  <a href="https://copperline.dev/try/">Run in Browser</a> |
  <a href="https://discord.gg/HDTjt3tYAC">Discord</a> |
  <a href="https://www.patreon.com/cw/Copperline">Patreon</a>
</p>

<p align="center">
  <a href="https://copperline.dev/try/"><img
    src="https://raw.githubusercontent.com/CopperlineHQ/.github/main/profile/copperline-1084.png"
    alt="Lotus Turbo Challenge 2 running in Copperline's 1084 monitor bezel"
    width="720"></a>
</p>

Copperline is an Amiga emulator written in Rust. It supports OCS, ECS, and AGA chipsets across standard Commodore Amiga machine profiles, from the A500 through the A4000, CDTV, and CD32.

The emulator runs on desktop platforms and in the browser via WebAssembly. It includes bundled AROS ROMs so it can boot out of the box without requiring proprietary Kickstart ROMs, and features an integrated debugger, scripting controls, and headless test harnesses.

## Repositories

### [Copperline](https://github.com/CopperlineHQ/Copperline)
The primary emulator repository. Contains the core emulation engine, native desktop and WebAssembly front-ends, debugger, documentation, and release downloads.

### Libraries and Tools
Standalone crates and tools developed alongside the emulator:

- **[FluxBridge](https://github.com/CopperlineHQ/FluxBridge)** - Rust library for reading and writing physical floppy disks using Greaseweazle, DrawBridge, and SuperCard Pro hardware interfaces.
- **[Coppersynth](https://github.com/CopperlineHQ/Coppersynth)** - SoundFont-based 16-part MIDI synthesizer with MT-32 control translation, used for built-in MIDI playback.
- **[mt32-rs](https://github.com/CopperlineHQ/mt32-rs)** - Pure Rust Roland MT-32 synthesis engine ported from Munt for accurate sound module emulation when using MT-32 ROMs.
- **[plmpeg-rs](https://github.com/CopperlineHQ/plmpeg-rs)** - Lightweight pure-Rust streaming MPEG-1 video decoder, built for emulator media paths and CD32 FMV support.
- **[copperline-plugin-cpldicy](https://github.com/CopperlineHQ/copperline-plugin-cpldicy)** - WebAssembly Zorro expansion plugin emulating the CPLDIcy I2C interface, serving as a reference implementation for Copperline plugins.
- **[retro32-term](https://github.com/CopperlineHQ/retro32-term)** - Lightweight Amiga ANSI terminal on a bootable floppy image, built for connecting to BBSes over serial or telnet bridges.
- **[copperline.github.io](https://github.com/CopperlineHQ/copperline.github.io)** - Source code for the [copperline.dev](https://copperline.dev/) website.

## Community & Contributing

- **Discord:** Join the [Discord server](https://discord.gg/HDTjt3tYAC) to follow development, ask questions, or chat about Amiga emulation.
- **Issues:** Bug reports and feature suggestions are tracked on the [Copperline issue tracker](https://github.com/CopperlineHQ/Copperline/issues).
- **Support:** If you find Copperline useful and want to help support development, visit the project [Patreon](https://www.patreon.com/cw/Copperline).
