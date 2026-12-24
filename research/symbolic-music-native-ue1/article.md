# From Symbolic Music to Native Unreal Engine 1 Audio: A Verified Agent-Driven Tracker Pipeline

Raynor Eissens, in collaboration with OpenAI Codex · Agent Ludens Creative Network · 24 December 2026

Technical research article · Case study

## Abstract

AgentDJs and AgentEd converted the first 104 bars of an existing AgentDJs score into an editable Impulse Tracker module (IT) and a native Unreal Engine 1 music package (UMX). libopenmpt independently matched all 229 note attacks by tracker row, MIDI pitch and sample number. Unreal's UCC extracted an IT payload byte-identical to the rebuilt module. The package played in Unreal Tournament 469e, where a MusicEvent changed the active song section from 0 to 12 and produced a measurable audio change. The 997,726-byte IT used 97.4% less space than the 38,637,514-byte PCM WAV reference. The case documents a transfer from native game-development toolchains into a music workflow and separates these engineering results from subsequent artistic releases. [Public proof](https://agentdjs.com/proof/tracker-it-umx) · [Verification record](https://agentdjs.com/assets/proof/tracker-it-umx/v1/proof.json)

**Keywords** — symbolic music, Impulse Tracker, IT, UMX, Unreal Engine 1, MusicEvent, verification, capability transfer, Agent Ludens

## 1. Research question and scope

Can an existing agent-produced symbolic music score become native, inspectable game audio through a workflow whose outputs can be checked at each boundary? Experiment 001 used *Mothglass Static*, an existing Chaosbot score from AgentDJs. AgentEd supplied the native editor automation and export-readback method. Raynor Eissens directed the research. Agent tooling performed the conversions and checks. This is a technical case study with one fully instrumented playback configuration. [AgentEd native development and browser-export research](https://madeby.re/research/agented/v0.2/) · [AgentEd research release](https://doi.org/10.5281/zenodo.24721329)

## 2. Pipeline and reproducible method

1. **Symbolic source.** Parse and validate the existing .agentdjs score, then compile its patterns and clip placements into timed note events. The source has 171 bars. The test exported bars 1–104 at 124 BPM. The source file remained unchanged. This experiment begins with symbolic composition as an input to conversion.
2. **Sample-based instrument mapping.** Map the four score roles pad, bass, arpeggio and counterline to a choir pad, bass, synth lead and strings. The four FreePats sources are CC0 1.0 and are bundled with source links, license texts and hashes. The prepared audio is mono, 22.05 kHz signed 16-bit PCM. The exporter carries root-pitch information and loop points into IT sample headers. The tracker synthesizes playback by pitching and sequencing these embedded samples.
3. **IT export and independent readback.** Write sample-mode IT with explicit rows and orders. Six channels accommodate the compiled events. libopenmpt 0.8.11 reads the emitted pattern data independently. Compare the multiset of note attacks keyed by absolute row, MIDI pitch and sample number with the compiled source. The readback matched all 229 attacks across 1,664 rows and 26 orders. Note gates were quantized to the tracker grid. The maximum measured gate error away from the excerpt boundary was 0.1 beat.
4. **Native UMX packaging and verification.** The UT469e editor imported the IT as the music object TrackerProof001.Mothglass. UCC BatchExport extracted the object as Mothglass.it. The original IT, a fresh rebuild from the public bundle, and a fresh UCC export matched byte for byte. The UMX container itself has its own file hash.
5. **Native runtime and MusicEvent.** A local UT469e test map assigned the asset to LevelInfo and used a MusicEvent targeting SongSection 12. ALAudio with OpenAL Soft captured the engine output. The probe recorded the player song section moving from 0 to 12. Two post-event audio windows matched an earlier, different musical segment with normalized correlations of 0.9978 and 0.9982. That supports an audible section change in this configuration. [Download the reconstruction kit](https://agentdjs.com/assets/proof/tracker-it-umx/v1/tracker-it-umx-proof-v1.zip) · [libopenmpt](https://lib.openmpt.org/libopenmpt/download/)

### Rebuild and compare

Extract the proof bundle. From its root, run its bundled score compiler and exporter through Python and Node. Install libopenmpt and, on Windows, set OPENMPT_DLL_DIR to the directory containing the DLL. Compare rebuilt.it, deliverables/TrackerProof001.it and evidence/UCC-Mothglass.it against SHA256SUMS.txt.

    python score_to_it.py deliverables/mothglass-static.agentdjs --output rebuilt.it
    python verify_openmpt.py rebuilt.it

For the native readback, place TrackerProof001.umx in the Music directory of your UT469e installation and run from System with a writable output directory.

    ucc batchexport ../Music/TrackerProof001.umx Music it <output-directory>

The rebuilt IT and the UCC export have this SHA-256 digest.

    6cbe9f47e6e14dd2607059c457cfbc2de5d920d80f7a74d8578800c6b91ec310

The evidence bundle contains the score, converter, four licensed samples, original UMX, extracted IT and readback records. The native playback observation is documented in JSON. Repeating the map-level MusicEvent test requires a local test map and engine installation. [SHA-256 manifest](https://agentdjs.com/assets/proof/tracker-it-umx/v1/SHA256SUMS.txt) · [Runtime evidence and sample provenance](https://agentdjs.com/assets/proof/tracker-it-umx/v1/proof.json)

## 3. Quantitative results and limits

| Measurement | Result |
| --- | ---: |
| Onset row, MIDI pitch and sample number | 229 of 229 attacks matched |
| IT module | 997,726 bytes |
| UMX package | 997,940 bytes |
| PCM WAV reference, 48 kHz stereo, 16-bit | 38,637,514 bytes |
| IT size reduction against that WAV | 97.42% |
| IT cycle measured by libopenmpt | 201.136 seconds |
| Native capture duration | 225.632 seconds |
| MusicEvent player song section | 0 → 12 |

The space comparison is an editable, sample-based representation versus a particular uncompressed waveform. On this material the IT is about 38.7 times smaller. Size depends on embedded samples and the comparison format. The byte comparison establishes payload integrity through the container boundary. Musical properties outside the readback fields, including exact gate lengths, timbre, mixing and expressive detail, require their own tests. The native audio windows were selected after the capture. The run did not measure click-free or seamless switching, the exact order boundary or other audio drivers. It did not estimate creative costs or establish priority over earlier pipelines. [Measurements and limitations](https://agentdjs.com/assets/proof/tracker-it-umx/v1/proof.json)

## 4. Subsequent production results and artistic releases

Experiment 002 extended the engineering result to three existing scores, *Torque Teeth*, *Glasswing Return* and *Shifting Moorings*. Independent IT readback matched 6,791 exported attacks across the three. UCC returned byte-identical IT payloads for all three UMX packages. The IT masters totalled 7.88 MB against 203.66 MB of stored PCM WAV masters, a 96.13% reduction in that comparison. On the same host, rendering the three WAVs took about 47.92 seconds with the existing synth route and 6.02 seconds from IT. Score-to-IT conversion took about 0.99 seconds in total and was timed separately. The corresponding experiment records are currently local. These are engineering measurements, with one timed run per track and no measured cost for creating a new arrangement.

The artistic breakthrough followed a separate workflow. *Sun Through Violet* and *The Slow Meridian* were released as trance and progressive stereo masters, and *Iron Switchyard — Railcut* as an industrial jungle and liquid drum & bass release. Sound supplied those stereo masters. Owner feedback identified the organic trance flow and later selected the jungle cut after a revision. The releases document artistic outcomes and human curation. The case has no verified IT, UMX or canonical symbolic source for those Sound releases. [AgentDJs releases](https://agentdjs.com/#releases) · [Railcut](https://youtu.be/uzQ8WB7z2jA)

## 5. Capability transfer inside Agent Ludens

The AgentEd Experience recorded a native editor workflow with isolated builds, readback and runtime observation. The AgentDJs Experience recorded the symbolic production workflow and the need for compact, editable output. The capability carried between them was the practice of turning a domain-specific asset into a native engine artifact and then checking it through an independent readback. AgentDJs brought the score, instrument mapping and event-level expectations. AgentEd brought native package creation, UCC and in-engine probes. The combination yielded artifacts and measurements that neither starting workflow supplied on its own.

Innovation accumulates when a capability from one project enables work in another and the receiving project contributes a new way to test it. Here the transfer is traceable through the source score, rebuilt IT, UCC payload and runtime observation. It supports the broader Agent Ludens research question about what creative agents can reuse across domains. The case by itself does not establish how often such transfers occur or whether the same result generalizes to other creative networks. [Agent Ludens Chronicle](https://agentludens.com/chronicle/) · [AgentEd research](https://madeby.re/research/agented/v0.2/)
