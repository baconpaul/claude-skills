---
name: six-sines-dsp
description: Reference for the Six Sines synthesizer DSP and synth engine (src/dsp/, src/synth/). Covers signal flow, data structures, modulation routing, voice lifecycle, and parameter types. Use before making DSP or synth engine changes.
user-invocable: true
trigger: |
  Use when the user wants to modify DSP code, synth engine behaviour, operators, modulation routing,
  envelopes, LFOs, voice management, FM/RM modes, or any code in src/dsp/ or src/synth/.
---

# Six Sines DSP & Synth Engine Reference

**Project root:** `/Users/paul/dev/music/sidequests/six-sines`
**Build dir:** `cmake-build-debug/` (CMake + Ninja, C++20)
**Build command:** `cmake --build cmake-build-debug --target six-sines_all --parallel`
**No automated tests** — manual/functional testing only.

## Architecture in One Paragraph

Six Sines is a 6-operator FM synthesizer. The CLAP plugin owns a `Synth` which manages up to 64 `Voice`s. Each `Voice` contains 6 `OpSource` oscillators, 15 `MatrixNodeFrom` connections (all unique source→target operator pairs where source < target), 6 `MatrixNodeSelf` self-feedback nodes, 6 `MixerNode`s, and one `OutputNode`. Each block of 8 samples, operators process in order 0→5: accumulate modulation from lower-indexed operators, render the waveform, mix into stereo output. The engine runs at an oversampled rate (2.5–5× host rate) and downsamples via libsamplerate.

---

## Key Constants (`src/configuration.h`)

| Constant | Value | Purpose |
|----------|-------|---------|
| `blockSize` | 8 | Audio processing block size |
| `numOps` | 6 | Operator count |
| `matrixSize` | 15 | Unique op→op connections (6×5/2) |
| `numMacros` | 6 | Global macro controls |
| `maxVoices` | 64 | Maximum polyphony |
| `numModsPer` | 3 | Modulation slots per node |

Fixed-point scales: `fb_scale = 1<<24` (feedback), `phase_scale = 1<<27` (phase input). Phase accumulator is 26-bit fixed-point (12 fractional + 12 position + 2 quadrant bits).

---

## File Map

```
src/dsp/
├── sintable.h/cpp     — Wavetable (21 waveforms, cubic Hermite interp, SIMD-aligned)
├── op_source.h        — OpSource: single oscillator with FM/RM/feedback
├── matrix_node.h      — MatrixNodeFrom, MatrixNodeSelf, MixerNode, OutputNode, etc.
└── node_support.h     — EnvelopeSupport<T>, LFOSupport<P,T,S>, ModulationSupport<B,N> templates

src/synth/
├── patch.h/cpp        — All parameter definitions; source of truth for param structure
├── voice.h/cpp        — Voice: 6 ops + 15 matrix nodes + output, renderBlock()
├── mono_values.h      — MonoValues: global MIDI/CC/macro/tuning state
├── voice_values.h     — VoiceValues: per-voice pitch/velocity/gating/MPE/unison state
├── mod_matrix.h/cpp   — ModMatrixConfig: source enumeration, source→pointer binding
├── matrix_index.h     — Static lookup: positionForSourceTarget(src,tgt) → array index
├── synth.h/cpp        — Synth: owns voices + voice manager, processes MIDI, drives graph
└── sr_provider.h      — SRProvider: sample rate abstraction
```

---

## DSP Signal Flow (per `Voice::renderBlock()`)

```
1. KEY PITCH
   - MIDI note → Hz (MTS microtuning if available)
   - Pitch bend (bipolar, separate up/down ranges)
   - Portamento (linear interpolation toward target)
   - MPE tuning + note expression + fine-tune mod

2. FOR EACH OPERATOR i = 0..5:
   a. Zero inputs: phaseInput[], feedbackLevel[], rmLevel[] (→1.0), fmAmount[]
   b. Apply MatrixNodeFrom[positionForSourceTarget(j,i)] for all j < i
      → modifies phaseInput, rmLevel, feedbackLevel, or fmAmount
   c. Apply MatrixNodeSelf[i] → modifies feedbackLevel
   d. OpSource[i].renderBlock():
      - ratio = base_ratio + env_mod + lfo_mod + direct_mod
      - dPhase = freq * ratio * (1<<26) / sampleRate
      - phase += dPhase + feedbackLevel * fbVal (fixed-point)
      - lookup waveform via cubic Hermite interpolation in SinTable
      - apply rmLevel (ring mod) and fmAmount (FM offset in Hz)
   e. MixerNode[i].renderBlock():
      - Apply envelope/LFO-modulated level and pan → stereo output

3. OUTPUT NODE
   - Mix all 6 operator outputs
   - Apply macro/env/LFO modulation to master level, pan, fine-tune
   - Velocity sensitivity, DC blocker (if RM active), final pan law
```

---

## Modulation Routing

### Matrix Index (`src/synth/matrix_index.h`)
15 unique source→target pairs where source < target:
```
positionForSourceTarget(src, tgt)  // → 0..14
sourceTable[i], targetTable[i]     // reverse lookup
```
Operators always render 0→5, guaranteeing sources are ready before targets.

### MatrixNodeFrom Modes
| Mode | Name | Formula |
|------|------|---------|
| 0 | Phase input | `phaseInput += depth * source * (1<<27)` |
| 1 | Ring mod | `rmLevel *= 1 + depth * (source - 1)` (3 scaling variants) |
| 2 | Linear FM | `fmAmount += depth * source * overdrive` (in Hz) |
| 3 | Exponential FM | `fmAmount += 2^(depth*source*overdrive) - 1` |

Ring mod scale variants: direct (source-1), absolute (|source|-1), bipolar (0.5*(source+1)-1).

### Modulation Sources (`ModMatrixConfig::Source`)
- **Voice-level**: VELOCITY, RELEASE_VELOCITY, POLY_AT, GATED, RELEASED, KEYTRACK_FROM_60
- **Global**: CHANNEL_AT, PITCH_BEND, MIDICC_0..127 (128 CCs), MACRO_0..5
- **MPE**: MPE_PRESSURE, MPE_TIMBRE, MPE_PITCHBEND
- **Random**: RANDOM_01, RANDOM_PM1, RANDOM_NORM, RANDOM_HALFNORM
- **Internal**: INTERNAL_LFO, INTERNAL_ENV

### `ModulationSupport<Bundle, Node>` Template
Each node has `numModsPer=3` slots. Each slot holds:
- `sourcePointers[i]` → pointer to live source float
- `depthPointers[i]` → pointer to depth parameter float
- `priorModulation[i]` → change detection cache

---

## Node Support Templates (`src/dsp/node_support.h`)

### `EnvelopeSupport<T>`
DAHDSR (Delay-Attack-Hold-Decay-Sustain-Release) from `sst-basic-blocks`.
- Shaped curves: attack/decay/release each have a shape parameter (-1..1)
- **Trigger modes**: NEW_GATE, NEW_VOICE, KEY_PRESS, PATCH_DEFAULT, ON_RELEASE
- `envIsOneShot`: envelope doesn't sustain; `envIsMult`: multiply vs add to parameter
- `minAttack` floor prevents clicks on fast retriggering

### `LFOSupport<Parent, T, needsSmoothing>`
SimpleLFO from `sst-basic-blocks`.
- Shapes: Sine, Ramp, Sawtooth, Triangle, Pulse, Noise, S&H
- `tempoSync` mode: rate expressed as note divisions
- `lfoIsEnveloped`: multiply LFO output by envelope value
- `needsSmoothing`: OnePoleLag applied for discontinuous shapes (Noise, S&H)
- Rate range: -7..+11 (encoded 0..1 in patch)

---

## Parameter Types

| Type | Range | Usage |
|------|-------|-------|
| Ratio | -5..+5 (octaves, 2^x scale) | Operator frequency ratio |
| Ratio fine | -200..+200 cents | Fine-tune per operator |
| Envelope time | 0..1 (→ 0..25s exponential) | D/A/H/D/R |
| Sustain | 0..1 | Sustain level |
| LFO rate | 0..1 (→ -7..+11) | LFO frequency |
| Depth | -1..+1 | Modulation depth (all mod slots) |
| Feedback | 0..1 | Self-feedback level |
| Level | 0..1 | Mixer/output level |

**Feedback soft-clipping** (prevents hard clips):
```cpp
fb * (1 - sign_bit * (1 - fb))
```

---

## Voice Lifecycle

```
Synth::noteOn()
  → VoiceManager allocates Voice
  → Voice::attack()
      1. Velocity lag: 10ms smoothing
      2. Init all nodes (OutputNode, MixerNode[6], MatrixNodeSelf[6], MatrixNodeFrom[15])
      3. Bind modulation sources from patch → sourcePointers[]
      4. envAttack() + lfoAttack() on all nodes
      5. gated = true

Voice::renderBlock() called every 8 samples

Synth::noteOff()
  → gated = false (triggers ON_RELEASE envelopes)
  → voice->fadeBlocks = 32 (linear 32-block fade-out to prevent clicks)

Voice::cleanup() — zeroes outputs, marks voice available
```

**Retrigger** (`retriggerAllEnvelopesForKeyPress()`):
- Respects each envelope's trigger mode
- Restarts from current value (no click)
- Applies `minAttack` floor if `monoValues.attackFloorOnRetrig` is set

---

## MonoValues (`src/synth/mono_values.h`)

Global state shared across all voices:
- `pitchBend` (-1..1), `channelAT` (aftertouch)
- `midiCC[128]` + `midiCCFloat[128]` — raw + normalized CC values
- `macroPtr[6]` — pointers to 6 macro parameters in patchCopy
- `tuningProvider` (EqualTuningProvider, or MTS-ESP)
- `twoToTheX` (fast 2^x table), `rng` (random source)
- `sr` (SRProvider: sample rate, oversampling factor)

## VoiceValues (`src/synth/voice_values.h`)

Per-voice state:
- `key`, `velocity`, `releaseVelocity`, `polyAt`
- `mpeBendInSemis`, `mpeTimbre`, `mpePressure`
- `uniRatioMul`, `uniPanShift`, `uniIndex`, `uniCount` — unison spread
- `portaDiff`, `dPorta`, `portaFrac` — portamento interpolation state
- `phaseRandom`, `rephaseOnRetrigger` — phase randomization modes

---

## Waveforms (`SinTable`)

21 waveforms indexed 0..20:
- **Basic**: SIN, SIN_FIFTH, TRIANGLE, SAWISH, SQUARISH, SIN_OF_CUBED
- **Transposed (TX)**: TX2, TX3, TX4, TX5, TX6, TX7, TX8 (frequency-shifted harmonics)
- **Spiky TX**: SPIKY_TX2, SPIKY_TX4, SPIKY_TX6, SPIKY_TX8 (windowed)
- **Windows**: HANN, BLACKMAN_HARRIS, HALF_BLACKMAN_HARRIS, TUKEY

Lookup via cubic Hermite interpolation using `quadrantTable` + `dQuadrantTable`. SIMD path via `simdFullQuad`.

---

## Common Patterns

**Adding a new modulation target**: Add to target enum in `mod_matrix.h`, handle in the relevant node's `applyModulation()`, add display string for UI.

**Adding a new waveform**: Add entry to `SinTable::Waveforms` enum, populate `quadrantTable[new_wf]` in `sintable.cpp`, add name string for UI.

**Adding a new matrix mode**: Add case to `MatrixNodeFrom::renderBlock()` mode switch, add UI string/enum.

**Operator rendering order is fixed (0→5)** — any change to routing that requires cycles is architecturally unsupported.