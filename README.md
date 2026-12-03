<h1 align="center">Fabfilter Saturn 3 - Multiband Saturation and Distortion Plugin for Windows 10/11</h1>

<p align="center"><i>Fabfilter Saturn 3 is a multiband distortion and saturation processor from FabFilter, built for mixing and sound design in any VST, VST3, AAX or CLAP host. It gives each frequency band its own drive, mix and character, so you can add grit to a snare's midrange without muddying the lows. Producers, mixing engineers and sound designers use it when a single broadband saturator is too blunt for the job.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-0891b2?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Fabfilter Saturn 3 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://lake-pixel.github.io/fabfilter-saturn-3/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Fabfilter Saturn 3

Fabfilter Saturn 3 is a multiband distortion and saturation plugin made by FabFilter, a Dutch audio software company known for interface design and DSP. What separates it from ordinary distortion plugins is that the frequency range is split into up to six bands, and every band gets its own drive, mix, dynamics and modulation settings rather than one global knob. That makes it less like a stompbox and more like six separate saturation processors sharing a single window.

It was built for people who work inside a DAW on Windows, so it runs as a plugin rather than a standalone program and appears in your effect list next to your compressors and EQ. It sits on individual tracks, on buses or across a full mix, and it coexists with the rest of your plugin folder without installing any helper applications or background services. The interface scales to your screen, hosts presets in a browser you can search, and saves everything inside your project file so a mix reopens exactly as you left it.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel or AMD dual-core, SSE2 support | Quad-core or better, recent generation |
| RAM | 4 GB | 8 GB or more |
| GPU or network | OpenGL 2.0 capable display | OpenGL 3.0, 1920x1080 or higher |
| Storage | 200 MB free for plugin files | 500 MB free, plus space for presets |
| Host | VST2, VST3, AAX or CLAP compatible DAW | 64-bit VST3 or CLAP host |

## What It Does

* Splits the incoming signal into as many as six frequency bands you can solo, mute and shape independently.
* Applies drive, mix and character per band, so each part of the spectrum gets its own saturation amount.
* Offers Amp, Drive and Rectify modes, each producing a distinctly different flavor of harmonic coloration.
* Modulates any parameter from a matrix of sources including envelopes, LFOs and MIDI, with per-band depth.
* Runs dynamics processing inside each band, letting you compress or expand before or after the saturation stage.
* Stores and recalls presets through a searchable browser with tags, favorites and user folders.
* Visualizes the spectrum and gain structure live so you can see where the harmonics and dynamics land.

## Why It's Useful

The most common problem Saturn 3 solves is a mix where some elements need grit and others need to stay clean, but they occupy the same frequency range. A drum bus is the classic case: the kick wants weight without distortion, the snare wants bite in the upper mids, and the hats want a touch of edge. With a broadband saturator you have one setting for all three and something always suffers. With Saturn 3 you drive the band where the snare lives and leave the low band nearly untouched, which is why people reach for it on drums and bass before anything else.

It is also useful when a sound needs movement rather than a static effect. Because the modulation matrix can sweep drive amount, band crossover points or mix over time, you can make a pad slowly saturate and then clear up, or have a bass line pulse with harmonics synced to the tempo. Doing that with separate plugins would mean chaining several devices and automating each one; here it is a handful of drags inside one window.

Finally, it saves you from committing too early. Since every band has its own dry and wet balance, you can dial in a subtle amount on a vocal and then revisit the decision weeks later by opening the project, because all the settings live in the session file. That frees you to experiment instead of printing effects to audio and hoping.

## Getting Started

1. Run the installer and choose the VST3 and CLAP formats for your DAW, then finish the wizard and restart your host so the plugin is rescanned.
2. Insert Saturn 3 on a single track such as a drum bus or bass, and let playback run while you look at the spectrum display.
3. Click the band count control near the top and set it to three or four bands to start, rather than jumping straight to six.
4. Solo one band and raise its drive knob until you hear the character you want, then unsolo and adjust mix to blend it back.
5. Open the preset browser, save your settings under a new name, and confirm the preset appears in your user folder.

## Common Tasks

**Add grit to a snare without touching the kick.** Insert Saturn 3 on the drum bus, solo the middle band around the snare's fundamental, raise its drive and mix, then unsolo and lower the low band's drive until the kick stays clean.

**Make a bass line breathe with the tempo.** Set the modulation matrix source to an LFO, sync it to your host tempo, and assign it to the drive amount of the low band so the saturation pulses on each beat.

**Tame harsh harmonics on a vocal.** Use the band dynamics section to compress the upper band before the saturation stage, then reduce overall mix until the vocal sits without sibilance.

**Save a signature coloration as a preset.** Dial in your band splits and drive settings, open the preset browser, and save to a user folder so the same character loads on the next project.

## FAQ

### Does Saturn 3 work as a standalone application?

No, it is a plugin only. You need a DAW or other host that supports VST2, VST3, AAX or CLAP, and the plugin will not launch on its own from the Start menu.

### Can I use Saturn 3 on more than one computer?

That depends on the license you buy from FabFilter. Their licenses typically cover multiple activations tied to your account, and you manage them through the FabFilter website rather than inside the plugin.

### Does Saturn 3 add latency that I need to compensate for?

It reports its processing delay to the host, so most DAWs compensate automatically. If you hear timing drift on parallel tracks, check that your host's plugin delay compensation is enabled.

### Can I automate individual band settings from my DAW?

Yes, every band parameter is exposed to the host for automation. Right-click a control in most hosts to reveal the automation assignment option, then draw your curve on the track.

## Notes

FabFilter and Saturn are trademarks of FabFilter B.V. This page is an independent informational writeup and is not affiliated with or endorsed by FabFilter; product names and features belong to their respective owners.