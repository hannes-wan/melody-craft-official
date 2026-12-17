# Melody Craft — Free Offline Audio to MIDI & Voice to MIDI Converter

<div align="center">

<h3>Turn a sung vocal, hummed melody, or solo bass take into editable MIDI with stepped pitch bends intact — level-matched Recording vs. MIDI A/B auditioning and piano-roll editing, 100% offline.</h3>

![Community Edition Free — No Account](https://img.shields.io/badge/Community%20Edition-Free%20%E2%80%A2%20No%20Account-10b981?style=for-the-badge)
![100% Local AI — Zero Audio Uploads](https://img.shields.io/badge/Privacy-100%25%20Local%20%E2%80%A2%20Zero%20Uploads-8b5cf6?style=for-the-badge)
![Expressive Pitch Bends — Overlap-Safe](https://img.shields.io/badge/MIDI-Stepped%20Pitch%20Bends%20%E2%80%A2%20960%20PPQ-2563eb?style=for-the-badge)
![Formats — WAV / MP3 / FLAC / OGG / M4A / AAC](https://img.shields.io/badge/Inputs-WAV%20%2F%20MP3%20%2F%20FLAC%20%2F%20M4A-d97706?style=for-the-badge)
![Standalone + Self-Contained VST3 / AU](https://img.shields.io/badge/Formats-Standalone%20%2F%20VST3%20%2F%20AU-0f766e?style=for-the-badge)
![Level-Matched A/B — Piano Roll Editor](https://img.shields.io/badge/Workflow-Level--Matched%20A%2FB%20%E2%80%A2%20Editor-475569?style=for-the-badge)

[![Community Edition: Free](https://img.shields.io/badge/Community_Edition-Free-16a34a?style=for-the-badge)](https://hannes-software.com/melody-craft/download/) [![Linux](https://img.shields.io/badge/Linux-Desktop-f59e0b?style=flat-square&logo=linux)](https://hannes-software.com/melody-craft/download/) [![Windows](https://img.shields.io/badge/Windows-Desktop-2563eb?style=flat-square&logo=windows)](https://hannes-software.com/melody-craft/download/) [![macOS](https://img.shields.io/badge/macOS-Desktop-64748b?style=flat-square&logo=apple)](https://hannes-software.com/melody-craft/download/)

**[Download Community Edition](https://hannes-software.com/melody-craft/download/)** · [Watch demo](https://hannes-software.com/watch/melody-craft/) · **[Bass vs. MIDI Samples](https://hannes-software.com/melody-craft/#media-samples)** · **[Browser Audio to MIDI](https://hannes-software.com/tools/audio-to-midi/)**

[Why Melody Craft](#why-melody-craft) · [Compare](#how-melody-craft-compares) · [Pipeline](#audio-to-midi-pipeline) · [Playbook](#solo-voice-and-bass-to-midi-playbook) · [Piano Roll](#piano-roll-and-pitch-bend-editing) · [DAW Handoff](#daw-handoff-and-self-contained-plugins) · [Editions](#community-edition-vs-optional-licensed-editions) · [Downloads](#downloads) · [FAQ](#frequently-asked-questions)

![Melody Craft piano roll showing a solo electric bass recording from E1 to D2 transcribed into eleven MIDI notes with overlaid pitch-bend curves and velocity stems.](https://images.hannes-software.com/assets/melody-craft/screenshots/melody-bass-roll-01-32d9c0ddab.webp)

<sub><strong>Melody Craft</strong> offline piano roll — an 11-note electric bass line (<code>E1–D2</code>) with stepped white pitch-bend curves overlaid directly on each note bar, aligned waveform cueing above, and editable MIDI velocity stems below.</sub>

</div>

---

> [!TIP]
> **Convert your first hummed idea in 15 seconds:** Drop a dry phone voice memo or solo vocal/bass clip (`WAV`, `MP3`, `FLAC`, `OGG`, `M4A`, or `AAC`) into **Melody Craft** with **Recognition style** on **Auto** and **Keep slides and vibrato** enabled. Click **Recording**, then flip to **MIDI** at matched loudness — every octave slip, split syllable, or smooth vocal glide jumps straight out to your ears.

---

## Why Melody Craft?

Most musicians trying to **convert voice to MIDI** or turn a raw **MP3 to MIDI** hit two frustrating walls: browser converters that force you to upload unreleased vocals to remote servers while flattening slides into robotic staircases, or raw command-line/plugin detectors that dump messy ghost notes into a DAW with no built-in way to proofread them against the original audio.

**Melody Craft** is dedicated **offline audio to MIDI converter software** engineered around single-line melodic accuracy and fast human verification:

- **Preserves real vocal scoops, vibrato, and bass slides:** When **Keep slides and vibrato** is on, Melody Craft overlays stepped MIDI pitch-bend curves right inside each piano-roll bar, displays musical cent spans (`ct`), and automatically centers the pitch wheel during polyphonic overlaps so adjacent notes never pull each other out of tune.
- **Level-matched Recording vs. MIDI A/B auditioning:** Flip between your original recording and built-in preview voices (`Grand Piano`, `Electric Bass`, `Strings`) at equal perceived loudness so volume bias never hides a missed attack or early release.
- **Deterministic recognition tuning without guesswork:** Switch between **Auto** (`40 ms`), **Cleaner** (`55 ms`), and **Detailed** (`25 ms`) modes plus **Onset threshold** and **Sustain threshold** sliders — then hit **File → Re-convert** locally in seconds.
- **Full piano-roll, velocity stem & non-destructive `.melodycraft` editing free in Community Edition:** Fix octaves, split double plucks, merge vibrato fractures, nudge phrasing, and save reusable `.melodycraft` projects locally without touching your source audio.
- **100% offline & self-contained (Windows, macOS & Linux):** Ships as a native desktop app plus v0.1.7 self-contained **VST3** and macOS **Audio Unit (AU)** bundles with detection models packaged right inside.

---

## How Melody Craft Compares

Choosing the right **audio to MIDI converter** depends on whether your source is a single expressive melody, a polyphonic chord recording, or a full mixed song:

| Tool | 100% Offline | Expressive Pitch Bends | Level-Matched A/B | Built-In Piano Roll + Velocity | Overlap-Safe Bend Centering | Linux Native | Account Required |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Melody Craft** | ✅ Local Native | ✅ Stepped Curves + Cents | ✅ Recording vs. MIDI | ✅ Full Editor | ✅ Automatic | ✅ AppImage + VST3 | ✅ None |
| **Spotify Basic Pitch** | ✅ Python / CLI | ✅ Polyphonic | ❌ Raw Output | ❌ External DAW | ⚠️ Manual | ✅ Python | ✅ None |
| **NeuralNote** | ✅ Plugin | ✅ Basic Pitch Core | ❌ Host Only | ❌ Host Only | ⚠️ Manual | ⚠️ Build | ✅ None |
| **Celemony Melodyne** | ⚠️ Auth Manager | ✅ Audio DNA | ✅ Audio Focus | ✅ Blob Editor | ✅ Audio Engine | ❌ No | ⚠️ Commercial |
| **Ableton Convert Melody** | ✅ Inside Live | ❌ No Pitch Bends | ⚠️ Manual Solo | ✅ DAW Clip | ❌ N/A | ❌ No | ⚠️ DAW License |
| **Online MP3-to-MIDI Sites** | ❌ Cloud Upload | ⚠️ Rare / Staircase | ❌ No | ❌ Rare | ❌ No | ⚠️ Browser | ⚠️ Limits / Ads |

[Read our full comparison of audio to MIDI converter software →](https://hannes-software.com/melody-craft/help/compare-audio-to-midi-converters/)

> [!NOTE]
> **Honest scope boundary — solo pitched sources only:** Melody Craft is built specifically for **one separately recorded pitched voice or instrument** (sung vocal, hummed melody, voice memo, electric bass, lead guitar, sax/wind, violin/cello, or solo synth). It is **not** a full-band stem splitter, polyphonic piano transcriber, or drum converter:
> - Recording has a full band? Split out the vocal or bass locally first in **[Session Craft](https://hannes-software.com/session-craft/)** ([see Quickstart](https://hannes-software.com/session-craft/help/quickstart/)).
> - Transcribing two-hand polyphonic piano? Use **[Keys Forge](https://hannes-software.com/keys-forge/)**.
> - Need 4- or 5-string bass TAB and notation? Use **[LowEnd Forge](https://hannes-software.com/lowend-forge/)**.
> - Transcribing drum beats to sheet music and GM MIDI? Use **[Backbeat Forge](https://hannes-software.com/backbeat-forge/)**.
> - Want to test a short clip right in your browser? Open our free **[Browser Audio to MIDI](https://hannes-software.com/tools/audio-to-midi/)** or **[Online Voice Recorder](https://hannes-software.com/tools/voice-recorder/)**.

---

## Audio to MIDI Pipeline

Every recording stays non-destructively read-only while **Melody Craft** runs local pitch and bend extraction, level-matched proofreading, and atomic DAW export:

```text
Solo Voice / Bass / Lead
 (WAV MP3 FLAC OGG M4A)
           │
           ▼
   Local Pitch & Bend
    Tracker (Offline)
           │
           ▼
  Auto / Cleaner / Detail
   + Onset & Sustain Tune
           │
           ▼
 Level-Matched A/B Mixer
   (Recording vs. MIDI)
           │
           ▼
 Piano Roll + Bend Curves
  + Velocity Stem Lane
           │
           ▼
   Save .melodycraft Free
           │
           ▼
  Standard MIDI (.mid) *
  960 PPQ + RPN Bends
  or Preview WAV Export *
```

<sub><code>*</code> Exporting <strong>Standard MIDI (<code>.mid</code>)</strong> and rendered preview <strong>WAV</strong> audio are optional licensed workflows (Professional / Team). Transcription, pitch-bend extraction, A/B preview, piano-roll editing, and <code>.melodycraft</code> project saving are all free in Community Edition.</sub>

---

## Solo Voice and Bass to MIDI Playbook

### Step-by-Step: Turn a Hummed Idea or Dry Take Into Clean MIDI

1. **Start with the cleanest mono source:** Use a dry vocal track before doubling, harmony, or heavy reverb — or hum clearly into a phone voice memo (or our free **[Online Voice Recorder](https://hannes-software.com/tools/voice-recorder/)**). Drop the `WAV`, `MP3`, `FLAC`, `OGG`, `M4A`, or `AAC` file into Melody Craft.
2. **Audit one tricky phrase first with level-matched A/B:** Pick a bar containing two repeated syllables and one held vowel. Set the playhead just before the first attack, listen on **Recording**, then flip to **MIDI** using **Grand Piano** (piano’s crisp transient makes timing and split syllables easy to spot — softer **Strings** can make well-timed notes feel late!). Right-click any suspect bar and choose **Set playhead to note**.

![Melody Craft comparing a sung vocal recording directly against its transcribed MIDI notes with level-matched playback.](https://images.hannes-software.com/assets/melody-craft/screenshots/melody-vocal-take-01-65436ff934.webp)

<sub><strong>Level-Matched Recording vs. MIDI A/B</strong> — hear the dry take and synthesized MIDI at equal loudness while tracking the aligned waveform and piano-roll playhead together.</sub>

### Recognition Styles & Threshold Tuning Matrix

Open **Settings → Preferences…** (`Ctrl+,`) when an entire take needs systematic cleanup, then save a `.melodycraft` snapshot before running **File → Re-convert**:

| Setting / Symptom | What Melody Craft Does | Best Real-World Use Case |
| --- | --- | --- |
| **Auto** *(default)* | Prunes unbent fragments shorter than `40 ms` (still keeps short articulated slides with bends) | Best first pass for nearly every solo vocal, bass, guitar, or wind recording |
| **Cleaner** | Raises unbent minimum duration filter to `55 ms` | Noisy bedroom mics, breathy vocal takes, acoustic fret squeaks, pick clicks |
| **Detailed (`Detail`)** | Lowers unbent minimum duration filter to `25 ms` | Fast vocal runs, quick hammer-ons, staccato woodwind lines, grace notes & trills |
| **One held vowel splits into 2–3 bars** | **Raise Onset threshold** slightly | Smooths vibrato-heavy vocals, bowed cello, or expressive sax sustains |
| **Two rapid plucks merge into one long bar** | **Lower Onset threshold** slightly (or right-click → **Split note here**) | Crisp repeated eighth notes on electric bass or picked acoustic guitar |
| **Quiet vocal tail cuts off early** | **Lower Sustain threshold** | Preserves tapering breathy vocal fades and nylon-string decay |
| **Room hum stretches notes across rests** | **Raise Sustain threshold** | Cleans reverberant rooms or noisy amp floors between phrases |
| **Want straight keyboard notes (no glides)** | Turn **Keep slides and vibrato** **OFF** | Quantized synth arps, step-sequenced bass, or rigid piano melodies |

![Melody Craft Settings menu showing Preferences for recognition styles, onset and sustain thresholds, and Edit notes toggle.](https://images.hannes-software.com/assets/melody-craft/screenshots/melody-settings-menu-01-06be19d7c2.webp)

<sub><strong>Deterministic Recognition Settings</strong> — dial <code>Auto</code>, <code>Cleaner</code>, or <code>Detail</code> alongside Onset, Sustain, and <code>Keep slides and vibrato</code>; identical settings always produce identical reproducible results.</sub>

[Convert voice to MIDI guide →](https://hannes-software.com/melody-craft/help/transcribe-solo-recording-to-midi/) · [Level-matched A/B verification →](https://hannes-software.com/melody-craft/help/ab-compare-recording-and-midi/)

---

## Piano Roll and Pitch-Bend Editing

Click **Edit notes** above the piano roll (or **Settings → Edit notes**) to polish your transcription before it ever enters a DAW:

### Complete Editing & Batch Tools Reference

| Tool / Action | How It Works | Why It Saves Time |
| --- | --- | --- |
| **Grid tempo (`BPM`) + Snap (`1/4`–`1/32`)** | Set BPM in the right-hand Inspector before quantizing | Aligns beat ruler visually AND writes exact BPM directly into exported `.mid` |
| **Select & Draw modes** | Drag pitch/start/end, or double-click empty space to draw | Fix an octave jump, trim a decay tail, or add a quiet pickup syllable in seconds |
| **Split note here** *(right-click)* | Cuts a merged bar at the exact waveform transient | Smoothly interpolates active pitch-bend curves across the split without breaking glides |
| **Merge selected / Merge with next** | Joins adjacent same-pitch fragments cleanly | Repairs held vowels fractured by strong vibrato |
| **Duplicate & Paste at playhead** | Copies a verified riff across noisy bars | Reuses a clean chorus motif instead of fixing the same phrase four times |
| **Batch phrase tools** | **Up/Down 1 semitone**, **Move earlier/later**, **Quantize note starts**, **Shorten/Lengthen ends** | Fixes a capo transposition or shifts a slightly late bass take in one click |
| **Velocity stem lane (`1–127`)** | Drag individual stems or adjust batch **Velocity offset** | Tames loud vocal plosives or lifts quiet ghost notes without flattening dynamics |
| **Pitch bend inspector (`ct`)** | Shows `Centered`, offset (`ct`), or `low to high ct` span | Verify exact vocal scoops and bass bends in musical cents instead of raw 14-bit numbers |

### How Overlap-Safe Pitch-Bend Centering Prevents Out-of-Tune DAW Synths

In Standard MIDI Format 0, every note on channel 1 shares one pitch wheel. If a bent bass slide rings slightly into the next struck note, raw converters drag the new note wildly sharp or flat. **Melody Craft solves this automatically:**

- Whenever two notes overlap, Melody Craft centers the channel pitch wheel to `0` (displaying **Centered while notes overlap** in the Inspector) and resumes the remaining note’s bend curve the instant the overlap ends.
- At the end of every bent note, Melody Craft writes a clean `0` reset point so downstream synths never get stuck off-pitch.
- Need a bent note’s full slide completely uninterrupted? Simply trim the overlapping neighbor edge by a few milliseconds — the Inspector immediately switches back to the full cent span.

[Read the complete piano roll, velocity & pitch-bend editing guide →](https://hannes-software.com/melody-craft/help/edit-notes-velocity-and-pitch-bends/)

---

## DAW Handoff and Self-Contained Plugins

### Dropping Exported MIDI Into Ableton Live, Logic Pro, REAPER, FL Studio, Cubase, Bitwig, or Ardour

When your A/B check passes and you export with **Professional** or **Team** (**File → Save MIDI** / **Export MIDI…**), Melody Craft writes a rock-solid **Standard MIDI Format 0** file engineered for instant compatibility:

- **Single track, MIDI channel 1 (`0`-indexed `0`):** Drops cleanly onto any synth, sampler, or notation track without splitting across stray MPE channels.
- **`960 PPQ` high-resolution timing + `Grid tempo` BPM:** Captures sub-`10 ms` slides and ornaments accurately without unwanted DAW tempo stretching, plus a quarter-second release tail so the final note never clips.
- **RPN pitch-bend sensitivity metadata:** Writes standard pitch-bend range metadata — **DAW tip:** if a synth bends too far or too little on import, match your virtual instrument’s pitch-bend wheel range to the exported RPN range (commonly `±2` or `±12` semitones).
- **Non-destructive atomic export:** Never modifies your source recording and auto-names `<stem>_melody.mid` cleanly without silently overwriting prior drafts. Need a quick demo bounce for a bandmate? Choose **File → Save audio** to render your preview instrument as standard `.wav`.

### Self-Contained VST3 & macOS AU Plugins (v0.1.7)

Version **0.1.7** packages the offline note-detection models directly inside `MelodyCraft.vst3` and macOS `MelodyCraft.component` (Audio Unit), so DAW audio-to-MIDI capture runs locally without requiring the standalone app to stay open.

[Read the cleaning presets & MIDI/WAV export guide →](https://hannes-software.com/melody-craft/help/cleaning-modes-and-export-workflow/)

---

## Community Edition vs. Optional Licensed Editions

**Melody Craft Community Edition is free to download and use** locally on Windows, macOS, and Linux — evaluate full transcriptions on your own recordings before ever deciding whether you need export:

| Capability | Community Edition (Free) | Professional & Team (Optional Licensed) |
| --- | :---: | :---: |
| **Offline Solo Audio to MIDI (`WAV`, `MP3`, `FLAC`, `OGG`, `M4A`, `AAC`)** | ✅ Included | ✅ Included |
| **Stepped Pitch-Bend Extraction (`Keep slides and vibrato`)** | ✅ Included | ✅ Included |
| **Level-Matched Recording vs. MIDI A/B & Built-In Preview Voices** | ✅ Included | ✅ Included |
| **Full Piano-Roll Editing (`Select`, `Draw`, `Split`, `Merge`, `Velocity`, `Snap`)** | ✅ Included | ✅ Included |
| **Recognition Style (`Auto`, `Cleaner`, `Detail`) & Onset/Sustain Tuning** | ✅ Included | ✅ Included |
| **Save & Reopen Non-Destructive `.melodycraft` Projects** | ✅ Included | ✅ Included |
| **Bundled Self-Contained VST3 & macOS AU Plugins (v0.1.7)** | ✅ Included | ✅ Included |
| **Export Standard MIDI (`.mid`) with 960 PPQ Timing & RPN Pitch Bends** | — | ✅ Included |
| **Export Rendered Preview Audio (`.wav`)** | — | ✅ Included |

[Compare desktop licensing details on hannes-software.com →](https://hannes-software.com/melody-craft/license/)

---

<div id="downloads"></div>

## Download Melody Craft 0.1.8

Melody Craft Community Edition is free to download and use.

- **Linux x64 (AppImage)** [melody-craft-0.1.8-linux-x64.AppImage](https://github.com/hannes-wan/melody-craft-official/releases/download/v0.1.8/melody-craft-0.1.8-linux-x64.AppImage) · 87.7 MiB
- **macOS universal** [melody-craft-0.1.8-macos-universal.dmg](https://github.com/hannes-wan/melody-craft-official/releases/download/v0.1.8/melody-craft-0.1.8-macos-universal.dmg) · 108.6 MiB
- **Windows x64** [melody-craft-0.1.8-windows-x64-setup.exe](https://github.com/hannes-wan/melody-craft-official/releases/download/v0.1.8/melody-craft-0.1.8-windows-x64-setup.exe) · 95.0 MiB

[SHA-256 checksums](SHA256SUMS) · [Installation help](https://hannes-software.com/melody-craft/download/)

<details>
<summary><strong>Platform Install Paths &amp; SHA-256 Checksum Verification (Click to Expand)</strong></summary>

<br>

Every official release ships with a complete [`SHA256SUMS`](SHA256SUMS) manifest so you can verify your installer before launching it:

- **Windows (`x64` `.exe`):** Direct NSIS installer (`Windows 10` / `Windows 11`). Also listed on the Microsoft Store. Installs the standalone desktop app and self-contained `MelodyCraft.vst3` plugin. Verify via PowerShell:
  `Get-FileHash .\melody-craft-*-windows-x64-setup.exe -Algorithm SHA256`
- **macOS (`Universal` `.dmg` — Apple Silicon & Intel):** Developer ID signed, notarized, and stapled for `macOS 13.0+`. Drag **Melody Craft** to **Applications**, plus optional `MelodyCraft.vst3` to **VST3** and `MelodyCraft.component` to **Components** for Audio Unit hosts. Verify via Terminal:
  `shasum -a 256 -c SHA256SUMS --ignore-missing`
- **Linux (`x64` `.AppImage`):** Portable bundle for mainstream `x64` distros (`glibc 2.35+`, PipeWire / PulseAudio / ALSA). Verify and launch via Terminal:
  `sha256sum -c SHA256SUMS --ignore-missing && chmod +x melody-craft-*.AppImage && ./melody-craft-*.AppImage`

</details>

---

## Troubleshooting & Architecture

<details>
<summary><strong>Troubleshooting Matrix — Split Vowels, Ghost Notes, Octave Jumps &amp; Synth Bend Range (Click to Expand)</strong></summary>

<br>

| Symptom | What to Check First | Exact Fix |
| --- | --- | --- |
| **One held sung vowel splits into multiple short notes** | **Onset threshold** & **Merge** | Raise **Onset threshold** in Preferences and run **File → Re-convert**, or select the adjacent fragments and choose **Merge selected notes**. |
| **Breaths or bedroom noise create tiny phantom notes** | **Recognition style** | Switch from **Auto** (`40 ms`) to **Cleaner** (`55 ms`) in Preferences and re-convert. |
| **Two quick bass plucks combine into one sustained note** | **Onset threshold** & **Split note here** | Lower **Onset threshold** slightly, or right-click at the waveform transient peak and choose **Split note here**. |
| **Fast runs or grace notes disappear after conversion** | **Recognition style** | Switch to **Detailed (`Detail`)** (`25 ms`) or double-click directly on the piano roll to draw the missing grace note. |
| **A bass note jumps up an octave mid-phrase** | Aligned waveform & **Select** drag | Flip **Recording** vs. **MIDI** on **Grand Piano** to spot the jump immediately, then drag the bar down 12 semitones in **Select** mode. |
| **Exported pitch bends sound exaggerated or tiny in my DAW synth** | DAW synth pitch-bend wheel range | Match your receiving virtual instrument’s pitch-bend sensitivity range to the exported RPN metadata (typically `±2` or `±12` semitones), or re-export with **Keep bends** off for straight notes. |
| **Full-band MP3 produces chaotic overlapping notes** | Source material scope | Isolate the solo vocal or bass stem offline first in **[Session Craft](https://hannes-software.com/session-craft/)**, then drop the isolated stem into Melody Craft. |

</details>

<details>
<summary><strong>Under the Hood — Local Inference, Deterministic Cleanup &amp; Atomic File Safety (Click to Expand)</strong></summary>

<br>

- **Zero cloud uploads:** Pitch tracking, bend-curve extraction, and preview synthesis run 100% locally in native Rust on your workstation — ideal for unreleased studio vocals and confidential client sessions.
- **Deterministic cleaning engine:** Auto (`40 ms`), Cleaner (`55 ms`), and Detail (`25 ms`) passes treat pitch-bend curves as genuine musical evidence and always return reproducible note graphs for identical settings.
- **Non-destructive atomic saves:** Source audio is never opened for writing; `.melodycraft`, `.mid`, and `.wav` outputs stage through temporary sibling files before atomic rename so a cancelled dialog or full disk never corrupts work.

</details>

---

## Frequently Asked Questions

<details open>
<summary><strong>1. How do I convert voice to MIDI or hum to music notes offline without uploading audio?</strong></summary>

<br>

Record a dry voice memo (or capture one with our free **[Online Voice Recorder](https://hannes-software.com/tools/voice-recorder/)**) and drop the `WAV`, `MP3`, `FLAC`, `OGG`, `M4A`, or `AAC` file into **Melody Craft**. All note detection and pitch-bend tracking run 100% locally on your computer with zero account login and zero cloud upload.

</details>

<details open>
<summary><strong>2. What is free in Melody Craft Community Edition, and what unlocks with a license?</strong></summary>

<br>

**Community Edition** includes full offline solo **audio to MIDI** transcription, stepped pitch-bend curve capture, level-matched **Recording vs. MIDI** A/B playback across built-in preview instruments, complete piano-roll & velocity stem editing, recognition threshold calibration, and saving/reopening `.melodycraft` projects for free. Exporting **Standard MIDI (`.mid`)** with pitch bends and rendered preview **WAV** audio are optional licensed workflows in **Professional** and **Team**.

</details>

<details open>
<summary><strong>3. Can Melody Craft convert a full multi-instrument MP3 song into MIDI?</strong></summary>

<br>

No — Melody Craft is purpose-built for **one solo pitched voice or instrument** (lead vocal, hummed tune, electric bass, lead guitar, sax, violin) so pitch bends and note boundaries stay surgical. For a full band mix, extract the vocal or bass locally first in **[Session Craft](https://hannes-software.com/session-craft/)**; for polyphonic two-hand piano recordings, use **[Keys Forge](https://hannes-software.com/keys-forge/)**; for drums, use **[Backbeat Forge](https://hannes-software.com/backbeat-forge/)**.

</details>

<details>
<summary><strong>4. How does Melody Craft compare to Spotify Basic Pitch and NeuralNote?</strong></summary>

<br>

**Basic Pitch** and **NeuralNote** are excellent free polyphonic neural extractors, but they output raw MIDI without a dedicated desktop verification environment. **Melody Craft** specializes in solo melodic takes and adds **level-matched Recording vs. MIDI A/B switching**, an aligned waveform timeline, stepped pitch-bend curves with cent readouts, automatic **overlap-safe bend centering**, a full velocity-stem piano roll, and saved `.melodycraft` projects. See our [full audio-to-MIDI comparison](https://hannes-software.com/melody-craft/help/compare-audio-to-midi-converters/).

</details>

<details>
<summary><strong>5. Does Melody Craft preserve vocal vibrato, scoops, and bass slides in MIDI?</strong></summary>

<br>

Yes. Leave **Keep slides and vibrato** enabled in Preferences and Melody Craft overlays stepped pitch-bend curves directly onto each piano-roll note, displays exact cent spans (`ct`) in the Inspector, and writes `960 PPQ` pitch-wheel data with RPN sensitivity metadata and automatic release centering into exported `.mid` files. Turn the toggle off anytime you want dead-center quantized notes with zero bend automation.

</details>

<details>
<summary><strong>6. Which audio file formats does Melody Craft accept?</strong></summary>

<br>

Melody Craft imports **`WAV`**, **`MP3`**, **`FLAC`**, **`OGG`**, **`M4A`**, and **`AAC`** files directly on Windows, macOS, and Linux. Clean, dry mono recordings give the sharpest note attacks and cleanest vibrato curves.

</details>

<details>
<summary><strong>7. Why does my DAW synth bend notes farther or less than the Melody Craft preview?</strong></summary>

<br>

Different virtual instruments default to different pitch-bend wheel ranges (`±2`, `±7`, or `±12` semitones). Melody Craft writes standard RPN pitch-bend range metadata into the Format 0 `.mid` file; if your synth ignores RPN messages, set its pitch-bend range parameter to match, or disable **Keep bends** for straight non-bent notes.

</details>

<details>
<summary><strong>8. Which cleaning preset should I choose for a noisy phone recording vs. a fast melody?</strong></summary>

<br>

Start on **Auto** (`40 ms`). Switch to **Cleaner** (`55 ms`) if breaths, room noise, or fret squeaks create extra tiny notes between phrases. Switch to **Detailed (`Detail`)** (`25 ms`) if fast vocal ornaments, hammer-ons, or grace notes are getting dropped. Always save a `.melodycraft` copy before choosing **File → Re-convert**.

</details>

<details>
<summary><strong>9. Can I convert a quick audio clip to MIDI in my browser without installing anything?</strong></summary>

<br>

Yes — for quick one-off browser checks, try our zero-login **[Audio to MIDI Converter](https://hannes-software.com/tools/audio-to-midi/)** web tool alongside our **[Music Note Frequency Chart](https://hannes-software.com/tools/note-frequency-chart/)** and **[BPM & Key Finder](https://hannes-software.com/tools/bpm-key-finder/)**. When you want offline privacy, stepped pitch-bend editing, and level-matched A/B proofreading, switch to desktop **Melody Craft**.

</details>

<details>
<summary><strong>10. Does Melody Craft work on Apple Silicon Macs and Linux?</strong></summary>

<br>

Yes. Direct downloads ship as a signed and notarized **macOS Universal DMG** (Apple Silicon & Intel, `macOS 13.0+`), a **Windows x64 installer**, and a **Linux x64 AppImage** — each paired with SHA-256 digests in [`SHA256SUMS`](SHA256SUMS).

</details>

---

## Explore More Offline Music Apps & Free Web Tools

Every app in the Hannes Software desktop suite runs **100% locally** on Windows, macOS, and Linux:

| Tool | What It Does | Link |
| --- | --- | --- |
| **Session Craft** | Local 6-stem audio splitter, speed/pitch slowdowner & A-B looper | [hannes-software.com/session-craft/](https://hannes-software.com/session-craft/) |
| **Pitch Craft** | Offline note-by-note vocal pitch-blob, vibrato & timing editor | [hannes-software.com/pitch-craft/](https://hannes-software.com/pitch-craft/) |
| **Keys Forge** | Offline AI two-hand piano audio-to-sheet-music & MIDI transcription | [hannes-software.com/keys-forge/](https://hannes-software.com/keys-forge/) |
| **LowEnd Forge** | Offline AI bass audio-to-4/5-string TAB, notation & MIDI converter | [hannes-software.com/lowend-forge/](https://hannes-software.com/lowend-forge/) |
| **Backbeat Forge** | Offline full-mix & stem drum transcription to 5-line score, PDF & GM MIDI | [hannes-software.com/backbeat-forge/](https://hannes-software.com/backbeat-forge/) |
| **Vocal Forge** | Offline 21-module vocal chain rack (de-esser, opto comp, reverb, VST3/AU) | [hannes-software.com/vocal-forge/](https://hannes-software.com/vocal-forge/) |
| **Free Browser Tools** | [Audio to MIDI](https://hannes-software.com/tools/audio-to-midi/) · [Voice Recorder](https://hannes-software.com/tools/voice-recorder/) · [Note Frequency Chart](https://hannes-software.com/tools/note-frequency-chart/) · [BPM & Key Finder](https://hannes-software.com/tools/bpm-key-finder/) | [All Web Tools](https://hannes-software.com/tools/) |

---

## System requirements

- **Windows:** Windows 10 or Windows 11 on x64.
- **Linux:** a mainstream x64 distribution with glibc 2.35 or newer, such as Ubuntu 22.04+, Debian 12+, Fedora, or openSUSE. New releases ship as AppImage.
- **macOS:** a current 64-bit macOS release.

## Community, Support & Legal

[Melody Craft help](https://hannes-software.com/melody-craft/help/) · [Report a bug](https://github.com/hannes-wan/melody-craft-official/issues/new?template=bug_report.yml) · [Private support](mailto:support@hannes-software.com) · [Security reports](SECURITY.md)

Hannes Software publishes Melody Craft installers here. The [software license](LICENSE.md) covers use and redistribution.
