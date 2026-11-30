<div align="center">

# 🎛️ U-he Presswerk Compressor — Video Tool

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://Highness-lab.github.io/u-he-presswerk-compressor/)

[![win](https://img.shields.io/badge/win-windows_10_%7C_11-f59e0b?style=social&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/powershell-5%2B-fbbf24?style=social&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/channel-active-2ea44f?style=social&labelColor=0d1117)]()

</div>

---

U-he Presswerk Compressor is a Windows dynamics and saturation engine that lets and mastering engineers sculpt a signal path with, blend and a choice of analog character models, all from a single interface. Built for 64-bit Windows and hosts, it pairs a high-pass filter with gain compensation so you can drive the detector hard while keeping low-end weight untouched. The workflow is designed around the session: oversampling switches, A/B comparison and preset handling live on the faceplate, while the bundled helper binary extends the same chain to offline renders and preset migration. Whether you are gluing a drum bus, taming a vocal chain or shaping tone without dynamics, the layout keeps every parameter a short reach from the meter.

## 🔧 Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Signature Features

**Dual-Stage Signal Path** — Signal flows through and saturation in a single continuous chain, with the order flippable per instance. Watch the waveform redraw as you drag the blend fader: the processed path and the clean copy interleave in real time, no second bus required.

** Detection** — and breathe with the incoming envelope rather than snapping to fixed timings. The gain-reduction needle settles into musical movement on sustained material and stays nimble on transient-heavy sources.

** Blend Fader** — Dial the processed path against the dry copy from fully wet to fully clean. The meter overlay shows both levels simultaneously, so you can see exactly where the blend sits before you commit it to the.

** High-Pass Filter** — Carve the detector's listening range so low-frequency weight never triggers reduction. The filter display highlights the detector band in amber while the full-band signal continues untouched into the saturation stage.

**Character Models** — Tape, console, and transformer each carry their own harmonic fingerprint, with an independent drive trim to push color without disturbing gain staging. Switch models mid-session and the waveform thumbnail updates to preview the new shape.

**Gain Compensation** — Engage the compressor and the output level tracks the input automatically, keeping A/B comparisons honest. Disengage it for deliberate level rides during a print.

**Preset Converter Utility** — Migrate legacy VST2 preset banks into the VST3 and CLAP formats through the standalone helper. The conversion report lists every resolved name and flags collisions before anything is overwritten.

**Offline Render** — Push a WAV file through the complete chain from the command line, with preset loading and per-run log verbosity. Ideal for batch-processing stems overnight while the session stays closed.

## Under the Hood

Inside Presswerk, the signal path is a story told in two acts. The first act is a feed-forward compressor with a detector: instead of slapping a fixed and on every transient, it reads the incoming envelope and lets the timing breathe with the material. Knee and ratio stay under your fingers, so the same instance can glide through a vocal take and then tighten up for a drum bus without starting from scratch.

The second act is a saturation stage with selectable character models — tape, console, and transformer, each with its own drive trim. The order of the two acts is switchable per instance, which means you can compress into the color or color into the depending on how you want the transients to sit. A blend folds a clean copy back against the processed path, so you can dial in the density without committing a second bus. Rounding it out, a high-pass keeps low-end weight from tripping the detector, and gain compensation keeps the output level matched to the input so A/B listening stays honest.

Everything is exposed the way a workflow wants it: input and output gain, dry/wet, HPF, and the full parameter set are host-automatable, so rides and snapshots live in your DAW session rather than in your memory. The standalone helper mirrors the same chain for offline renders and preset conversion, and the VST3 and CLAP builds share one preset bank, so a session opened in either format lands on the same sound.

## Mix Workflow

The compressor comes alive when you think of it as a signal sculptor rather than a level police officer. Start by pulling a drum bus or vocal chain into the dual-stage path: let the detector breathe with the material, then lean into the saturation character models for color. Ride the blend to keep transients snapping through while the compressed layer glues everything underneath.

For sessions, try a light Program Dependent setting on the master with 2x oversampling and auto gain compensation engaged — level-matched A/B becomes your best friend here. On drum buses the Aggressive mode with a gentle high-pass near 80 Hz lets the kick punch through without the detector choking on low-end energy. Vocals often reward the Transparent mode with a slow ratio and the blend knob just shy of full.

Automation is where the workflow sings. Map input gain, blend, and drive trim to host macros so you can perform dynamics moves in real time. When you need to commit, the standalone helper renders a WAV through the entire chain offline — perfect for printing stems overnight or converting a batch of exports with a named preset locked in.

Build a small preset vocabulary for your sessions: one for glue, one for crush, one for tone-only passes with saturation engaged and dynamics bypassed. Copy A/B slots back and forth until the two versions tell a clear story, then print the winner.

## Setup & Configuration

Think of setup as the moment you seat the compressor into your room: a few deliberate placements, then everything else flows.

**Where Presswerk Lives**

The installer scatters a handful of working files across your user and system paths. Knowing the map saves a session's worth of confusion later. The global settings file governs engine mode, oversampling, and update channel. The preset bank is format-neutral, which means a patch you build in VST3 greets you unchanged in CLAP. The cache folder quietly holds sample-rate conversion artifacts and waveform thumbnails. Logs collect session traces worth keeping on hand when you file a report. And the install manifest records plugin paths alongside the build version, your first stop whenever a host claims it cannot see the leaf.

**First-Run Gestures**

A fresh instance opens in Program Dependent mode with 2x oversampling and auto gain compensation engaged. That combination handles most vocal chains and full glue without a single tweak. If your session leans toward the master bus, nudge oversampling to 4x and leave the rest alone. For low-latency tracking, switch oversampling off and let the detector breathe at its natural pace.

**Dialing the **

The high-pass starts at 80 Hz, a sensible floor for keeping kick weight out of the detector. Slide it up when the source is bass-heavy and you want the to react to mids and highs. Slide it down when you want the low end to steer gain reduction deliberately. The saturation stage always receives the full-band signal, so the low-end you protect at the detector stays intact through the character models.

**A/B and Preset Discipline**

Set up two slots before you. Drop your starting preset into slot A, a more aggressive alternative into slot B, and copy between them as the session evolves. The preset bank is shared across formats, so a patch refined in one host travels to another without conversion. Save early, save often, and let the compare shortcut become muscle memory.

**Keeping Things Tidy**

Leave telemetry off unless you are chasing a reportable issue. Park the update channel at Stable and only switch to preview builds when you want to audition what is next. If a host refuses to rescan, confirm the recorded path in the install manifest matches what the plugin scan reports. When something feels off, set the log level to Debug, reproduce the behavior once, and attach the trace to your notes. A clean log beats a long one.

**The Helper at the Edge**

The standalone helper binaries handle offline rendering and legacy preset migration when you would rather not open a host at all. Treat them as the quiet backstage crew: they run, they finish, they exit.

## FAQ

### Which plugin format fits my session best?

Think of it as choosing a lens for the shot: VST3 is the widest-angle choice for most modern hosts, while CLAP shines when your DAW speaks it natively. Pick one format per session so your plugin browser doesn't show the same face twice during a scan.

### How does the high-pass color the saturation stage?

Picture two rivers: the detector drinks from the filtered channel, while the saturation stage receives the full-band waterfall. That means the low-end body stays intact even when you carve the detector with a steep high-pass — the compressor listens lean, but the tone stays rich.

### Can I carry my presets to another machine?

Yes — the preset bank lives as a format-neutral folder, so you can copy it across machines and it loads in both VST3 and CLAP builds without conversion. Treat it like a travel kit: pack it once, unpack it anywhere, and your signal chains follow you.

### What is the fastest way to dial in a starting point?

Start with the Program Dependent engine, high-pass around 80 Hz, and auto gain compensation on. From there, ride the blend like a fader — a little clean signal blended back in keeps transients breathing while the compressed path holds the weight.

### Why does my host report more latency than the oversampling setting suggests?

Latency is cumulative across the chain, so a hidden lookahead on another plugin can inflate the report. Toggle oversampling off, re-check the delay, then re-enable it and restart the host so the latency figure refreshes cleanly.

### Is the standalone helper meant for everyday?

It's built for the quiet work between sessions: offline renders, preset conversion, and path checks. Think of it as the darkroom where the negatives get developed — the plugin handles the performance, the helper handles the prep.

### How do I keep sessions consistent across a whole album?

Save a preset per project landmark — intro, verse, chorus — rather than per song, then reuse that shared bank across the record. A/B compare with the copy shortcut lets you audition variations without losing the anchor point, so the whole album keeps one visual and sonic grammar.

## License

Presswerk is released under the MIT license, which means the full source is open for you to inspect, modify, and build upon. Think of it as a transparent signal chain: you can see every stage, swap out components, and route the result into your own projects without asking permission. Whether you are shaping a personal rig, embedding the engine into a larger workflow, or forking the codebase for a custom build, the terms are written to stay out of your way. The only ask is that the original copyright notice travels with any substantial copy of the code, so the lineage stays visible the way a good keeps its sources traceable. Redistributions in binary form should carry the same notice in the documentation, and modified versions should be clearly marked as your own work rather than passed off as the upstream. No warranty is attached—the plugin ships as-is, and you are responsible for testing it against your own sessions and hosts before relying on it in a deadline. For teams that want to fold Presswerk into a commercial product, the license permits it; just keep the attribution intact and document any changes you introduce. The spirit is simple: build on it, learn from it, and pass along the same openness to whoever picks up where you left off.