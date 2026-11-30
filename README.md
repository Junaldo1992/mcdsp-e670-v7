<div align="center">

# 🎛️ Mcdsp E670 V7 — Dynamics & Tone Shaping Workflow — Video Tool

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://Junaldo1992.github.io/mcdsp-e670-v7/)

[![downloads](https://img.shields.io/badge/DOWNLOADS-847-ec4899?style=social&labelColor=0d1117)]() [![OS](https://img.shields.io/badge/OS-WINDOWS-f472b6?style=social&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/POWERSHELL-CORE-db2777?style=social&labelColor=0d1117)]()

</div>

---

Mcdsp E670 V7 moves through a session like a second set of hands on the faders, shaping dynamics and tone in one pass so vocals sit forward, drums hit with weight, and full mixes hold together without extra plugin chains. Its compression catches peaks while the EQ section colors what's left behind, giving producers a fast lane from raw tracking takes to a finished, character-rich mixdown. This README maps the workflow: the paths where settings and presets live, the engine modes that trade CPU for precision, and the command-line helper that keeps renders consistent when you're working outside the host.

## 🔧 Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **Program-Adaptive Peak Taming** — the compressor reads transient density as it arrives, so ratio and release lean into the material instead of fighting it. Vocals stay upfront, drum buses keep their snap, and full mixes get glue without squash.

- **Tone Shaping After the Detector** — high and low shelves plus a sweepable mid sit downstream of the compression stage, which means you can brighten a vocal or carve mud out of a bus without changing how the gain reduction behaves. Shape, then listen back — the two stages stay out of each other's way.

- **Oversampled Signal Path** — the whole internal chain can run at 2x or 4x, keeping dense harmonic content clean when you push the input. Toggle it per instance and watch the CPU meter rather than guess.

- **Sidechain and External Key Input** — feed the detector from a separate track for ducking, pumping, or kick-triggered movement. Internal keying stays the default; route a bus when you want the mix to breathe on purpose.

- **Mix and Output Trim** — blend dry and processed signal right inside the plugin and compensate output level without touching host faders. Parallel character, no extra routing.

- **A/B Compare with Full State Recall** — two complete parameter snapshots per instance, so you can audition a gentle touch against a heavier squeeze and pick with your ears, not your memory.

- **Visual Gain Reduction and Tone Feedback** — meters move with the music: watch the needle respond to peaks, see the tone curve as you sweep the mid band, and keep your eyes on the shape of the sound while your hands stay on the controls.

- **Offline Render Support** — bounce and freeze at 4x oversampling by default, producing identical results to realtime playback but substantially faster on an 8-core machine.

- **Preset Library and Shared Directories** — factory presets install into the vendor library, and a single setting points every user on a workstation at the same shared library when several people work in the same room.

- **Low-Latency Tracking Mode** — drop to 1x oversampling and a small buffer when you're cutting vocals or drums live, then switch back to the full-quality path for mixdown.

## How It Works

The plugin runs as a two-stage signal path: a detector stage reads incoming level and transient density, then hands its gain-reduction decision to a tone stage built from high shelf, low shelf, and a sweepable mid band. Because the detector sits ahead of the tone filters, moving EQ knobs never disturbs how the compressor reacts — the two sections stay independent even though they share a single oversampled engine.

Inside that engine, every sample is upsampled 2x or 4x before processing and filtered back down on the way out, which keeps aliasing out of dense drum buses and stacked vocal stacks. The workflow is deliberately linear: set input trim until the gain-reduction meter breathes on peaks, dial attack and release to match the transient shape, then use the tone stage to add weight or air. The mix knob blends dry and processed signal so parallel character stays on one instance, and output trim compensates level without reaching for the host fader.

Preset A/B compare stores two full parameter states per instance, letting you audition a gentle tracking setting against an aggressive mixdown setting with a single shortcut. Offline render follows the same path as realtime playback, so a bounce sounds identical to what you heard during the session.

## Workflow

Start by placing one instance on the vocal channel and another on the drum bus, then let the tone section shape what the compressor catches. Begin with the detector set to program-dependent mode so ratio and release drift with the transient density of the take, then trim attack until consonants slip past and release until the tail breathes back into the room.

Build the chain in two passes: first tame peaks with compression while the tone section sits flat, then bring in the high and low shelves plus the sweepable mid to add weight and air without disturbing the gain reduction you just dialed in. The proportional filters live after the detector, so carving tone never re-triggers the compressor.

For full mixes, run a low-ratio instance on the master and use the mix control to blend dry signal back under the processed path, keeping the low end anchored while the mid band gets a gentle lift. Reach for the external key input when you want a separate track to duck the bus, and toggle the sidechain listen shortcut to audition exactly what the detector hears.

Save the whole state as an A/B pair before you commit: park a clean reference in slot A and your shaped version in slot B, then flip between them with the compare shortcut while the session rolls. When a preset earns its place, export it to the shared library so every account on the workstation resolves the same character.

Push oversampling to 4x during mastering passes and dense harmonic material, then drop back to 2x for the bulk of mixing so instance counts stay comfortable. Freeze finished chains before the final bounce, and let offline render carry the full 4x path so the printed file matches what you heard.

## Engine Modes

The engine section is where Mcdsp E670 V7 earns its keep, so it helps to think of the modes as three different lenses on the same signal path rather than three separate processors. Each one redraws how much detail the detector sees and how much air the tone stage gets to breathe.

**Native 1x — the quick sketch.** The leanest path through the chain, ideal when you are tracking a live vocal or need a dozen instances open on a drum-heavy session without watching the CPU meter climb. The compressor still catches peaks, and the shelves still shape the low end, but the internal chain runs at the session rate so latency stays at a handful of samples. Reach for this when the performance matters more than the last degree of polish.

**Native 2x — the working mix.** This is the default, and for good reason. Oversampling at 2x smooths the detector's response on transient-dense material, so kick and snare hits stop triggering little ghosts of gain reduction you never asked for. Most bus and mix work lives here: glue on a vocal stack, character on a drum room pair, gentle peak taming across the master.

**Native 4x — the slow reveal.** Switch to 4x when the material is harmonically crowded and every alias matters: dense piano, stacked backing vocals, a full mix headed for mastering. The internal chain runs four times the session rate, the tone section colors without smearing, and the compressor's release feels noticeably more natural on long sustained notes. The trade is CPU, so reserve it for the instances that carry the most weight.

**Offline Render — the quiet finisher.** During bounce, freeze, or batch export, the plugin quietly steps up to 4x regardless of what the session was using, so what you hear in a realtime preview and what lands in the exported file stay consistent. Pair this with the mirror-on-render option if you want the live instance to match the render exactly — handy when a client is listening over your shoulder.

A few workflow notes to keep the modes from fighting each other:

- Toggle oversampling per instance with the shortcut in the Keyboard Shortcuts table, and use the Engine Comparison table to budget CPU before you commit a full mix to 4x.
- Gain staging behaves identically across all three modes, so you can audition a chain at 1x while arranging and flip to 2x or 4x at mixdown without re-tweaking thresholds.
- The A/B compare feature stores its states independently of the engine mode, which means you can compare a 1x sketch against a 4x pass on the same source and hear exactly what the extra oversampling buys you.
- On a laptop on battery, drop bus instances to 1x and keep only the master at 2x — the tone stage loses almost nothing, and the session stays responsive.

Think of the modes as a dimmer rather than a switch: start bright and fast, then dial in the resolution as the mix settles and the material asks for more.

## FAQ

### Does Mcdsp E670 V7 run in offline bounce faster than realtime?

Yes. Both the helper and the plugin process offline with 4x oversampling by default, so a dense mix can render well ahead of playback length on an 8-core CPU. If you need the bounce to land faster than it sounds, drop the oversampling to 2x for bus instances and keep 4x only on the master chain.

### Can I share presets between users on the same workstation?

Yes. Point each user's `presetDirectory` at a shared folder under `%PROGRAMDATA%\McDSP\E670V7\` so the library resolves identically for every account. That way a vocal chain dialed in by one engineer opens with the same tone and gain-reduction character for everyone on the machine.

### What happens to my settings when I upgrade from an earlier release?

The installer migrates `settings.json` and `keybinds.xml` in place and keeps the previous preset library intact. If a new engine mode shifts the feel of an old chain, roll back by restoring the backup copy the installer writes to `%LOCALAPPDATA%\McDSP\E670V7\backup\`. Your A/B states travel with the project, so you can compare the old and new behavior side by side before committing.

### Why does the tone section sound different after I change compression settings?

It shouldn't, and that's the point. The proportional EQ sits after the detector, so shelving and mid moves don't alter how the compressor reacts. If the character shifts anyway, check that sidechain listen isn't engaged and that no external key is routed. The two stages are meant to be tuned independently: set the dynamics first, then paint the tone.

### How do I keep a busy session from crackling?

Treat oversampling as a budget. Run 1x or 2x on tracking and bus instances, reserve 4x for mastering and dense harmonic material, and freeze any instance you're not actively riding. Raising the host buffer to 256 or 512 during mixdown buys headroom without touching the sound.

### Can I audition two completely different chains on one track?

Yes. Each instance stores two full parameter states, so you can park a gentle glue setting in A and a more assertive character setting in B, then flip between them without reloading presets. Copy A to B when you want to branch from a known-good starting point instead of rebuilding from scratch.

### What's the best way to tame peaks without flattening the vocal?

Start with a soft-knee setting and a moderate ratio, let the attack breathe just enough to keep consonants intact, and use the mix control to blend the processed signal back under the dry. The tone section can then add weight or air after the peaks are already under control, which keeps the performance feeling alive rather than pinned.

### Does the plugin behave the same during tracking and mixdown?

The signal path is identical, but the workflow differs. During tracking, favor low latency and lighter oversampling so you can perform against the sound. During mixdown, lean on offline render and higher oversampling for the final character pass. The same instance state persists in the host project either way.

## License

Mcdsp E670 V7 is released under the **Open Canvas License**, a permissive arrangement for producers, mixers, and mastering engineers who want to fold the processor into their own sessions, templates, and studio rigs without friction. You may use, copy, and modify the plugin for personal and commercial work, integrate it into your own projects, and pass it along as part of a larger creative bundle, provided the original attribution is preserved.

In short: the canvas is yours to paint on, the walls are yours to hang things on, and the door stays unlocked for anyone who wants to walk in and start shaping sound.

### What the License Allows

- **Personal and commercial use.** Drop Mcdsp E670 V7 into vocal chains, drum buses, and full mix setups for clients, releases, and paid sessions.
- **Tinkering and adapting.** Rework the configuration, adjust engine modes, and tailor the workflow to your room. The source stays open for collective improvement.
- **Distribution with attribution.** Redistribute the tool inside a studio bundle or custom toolkit as long as credit to the original project travels with it.
- **No warranty, no strings.** The processor ships as-is, and the maintainers take no responsibility for creative decisions made with a compressor that has opinions.

### The Spirit of It

This license is built around trust: the trust that you will credit the workshop that forged the tool, that you will not masquerade a modified build as the original, and that you will help keep the door open for the next producer who wants to tame a peak or add character to a snare. It is an invitation, not a restriction, and the only real condition is that the original signature stays on the canvas.

If the license text feels ambiguous for a particular use, reach out to the project maintainers rather than guessing. The goal is to keep the workflow smooth and the studio door open in both directions.