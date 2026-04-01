---
name: shortcircuit-engine
description: Reference for the ShortCircuit XT engine (src/scxt-core/). Covers Engine/Patch/Part/Group/Zone hierarchy, voice management, DSP processors, modulation, sample loading, browser, and IO. Use before making engine or DSP changes.
user-invocable: true
trigger: |
  Use when working on engine code, DSP, voice management, sample loading, browser, or anything in src/scxt-core/.
---

# ShortCircuit XT Engine Technical Reference

**Project root:** `/Users/paul/dev/music/shortcircuit-xt`
**Build dir:** `ignore/build` (CMake + Ninja, C++20)
**Build command:** `cmake --build ignore/build --target shortcircuit-products --parallel 8`
**Test command:** `cmake --build ignore/build --target scxt-test --parallel 4 && ./ignore/build/tests/scxt-test`

---

## 1. Hierarchy and Ownership

```
Engine (singleton audio processor)
  └─ Patch (container of all parts)
      └─ Part[0..15] (MIDI channel responders, has per-part effects)
          └─ Group[*] (monophonic/polyphonic containers)
              └─ Zone[*] (sample selector + processor chain)
                  └─ Voice (active polyphonic voice playing a zone)
```

**Key Classes:**
- `Engine` (`engine/engine.h`): Main audio processing hub; owns Patch, SampleManager, Browser, VoiceManager
- `Patch` (`engine/patch.h`): Container of 16 parts; manages buses (main + part + aux)
- `Part` (`engine/part.h`): MIDI port/channel responder; contains groups and per-part effects
- `Group` (`engine/group.h`): Zone container with group-level output settings and modulators
- `Zone` (`engine/zone.h`): Individual sample playback unit; keyboard/velocity mapping + modulation
- `Voice` (`voice/voice.h`): Active voice tied to a zone; processes generators, effects, envelopes

---

## 2. Key Constants (`configuration.h`)

| Constant | Value | Purpose |
|----------|-------|---------|
| `blockSize` | 16 | Audio processing block size |
| `numParts` | 16 | MIDI channels / parts |
| `numAux` | 4 | Auxiliary buses |
| `maxVoices` | 512 | Maximum polyphony |
| `lfosPerZone` | 4 | LFOs per zone |
| `egsPerZone` | 5 | Envelopes per zone (AEG + 4 modulation) |
| `lfosPerGroup` | 4 | LFOs per group |
| `egsPerGroup` | 2 | Envelopes per group |
| `maxGeneratorsPerVoice` | 64 | Multi-sample playback slots |
| `modMatrixRowsPerZone` | 18 | Voice mod matrix depth |
| `modMatrixRowsPerGroup` | 18 | Group mod matrix depth |
| `processorsPerZoneAndGroup` | 4 | Effect slots per zone/group |
| `maxEffectsPerPart` | 4 | Effects per part |
| `maxEffectsPerBus` | 4 | Effects per bus |

---

## 3. Audio Thread Processing Flow

`Engine::processAudio()` is called once per block (16 samples):

1. **Message Queue Processing** — drain serialization→audio queue for mutations
2. **Transport Update** — update phasors via `updateTransportPhasors()`
3. **Patch Processing** — `Patch::process(*this)`:
   - Clears all buses (main, part[0..15], aux[0..3])
   - Processes each active Part → Groups → Zones → Voices
   - Accumulates zone outputs → part bus → plugin routing
   - Processes part effects
   - Routes part buses to aux buses via sends
   - Routes to main bus and plugin outputs
4. **Preview Voice** — if active, accumulate to main bus
5. **VU Metering** — update bus VU levels
6. **Voice Display State** — update SharedUIMemoryState at ~30 Hz

### Voice Lifecycle

- MIDI note-on → `processNoteOnEvent()` → `findZone()` → VoiceManager responder creates voices
- Voices allocated from pre-allocated array `voices[0..511]`
- Note-off → voice release phase
- Voice termination → fade out over 8 blocks → reclaim

---

## 4. Patch and Buses

**Patch::Busses:**
- `mainBus` — stereo accumulator (BusAddress::MAIN_0)
- `partBusses[16]` — BusAddress::PART_0 through PART_15
- `auxBusses[4]` — BusAddress::AUX_0 through AUX_3
- `pluginNonMainOutputs[20]` — VST/AU outputs

Each bus: up to 4 effects in series, sends to aux buses (pre/post-FX or post-VCA), VU metering.

---

## 5. MIDI and Note Routing

**MIDI Event Processing:**
- `processMIDI1Event(port, data[3])` — standard MIDI byte input
- `processNoteOnEvent(port, channel, key, note_id, velocity, retune)` — calls `findZone()`
- `findZone()` iterates: Part (check MIDI channel) → Group (check trigger conditions, keyswitch latches) → Zone (check key/velocity range)
- Returns array of matching zones; VoiceManager decides allocation by play mode

**Zone Discovery in `findZone()`:**
1. Iterate active, unmuted parts
2. Check MIDI channel responsiveness
3. Per group: apply transpose, check trigger conditions, check keyswitch latches
4. Per zone: check keyboard range + velocity range

---

## 6. Voice Architecture (`voice/voice.h`)

```cpp
struct Voice {
  engine::Zone *zone;
  engine::Engine::pathToZone_t zonePath;
  int8_t sampleIndex;

  std::array<dsp::GeneratorState, 64> GD;      // Generator state
  std::array<dsp::GeneratorIO, 64> GDIO;       // Generator audio buffers
  std::array<dsp::GeneratorFPtr, 64> Generator; // Function pointers
  int16_t numGeneratorsActive;

  dsp::processor::Processor *processors[4];    // Voice effect chain

  ahdsrenv_t &aeg;                             // Amplitude Envelope (EG[0])
  std::array<...> eg[4];                       // 4 modulation envelopes

  scxt::voice::modulation::Matrix modMatrix;
  modulation::MatrixEndpoints *endpoints;

  uint8_t key, originalMidiKey;
  float velocity, releaseVelocity;
  bool isGated, isVoicePlaying, isVoiceAssigned;
  float output[2][blockSize << 2];
};
```

**Voice Processing Loop (`Voice::process()`):**
1. Update envelope generators
2. Process modulation matrix (LFOs, envelopes, random → targets)
3. Calculate voice pitch (MIDI key + pitch bend + MPE + glide + modulation)
4. Update generator playback ratios
5. Run generator (sample playback with interpolation)
6. Pan and amplitude modulation
7. Run voice effect chain
8. Accumulate to output

---

## 7. Generators (`dsp/generator.h`)

```cpp
struct GeneratorState {
  int16_t direction;              // +1 forward, -1 reverse
  int32_t samplePos;              // Current sample position
  int32_t sampleSubPos;           // Sub-sample fractional (Q24)
  int32_t playbackLowerBound;
  int32_t playbackUpperBound;
  int32_t loopLowerBound;
  int32_t loopUpperBound;
  int32_t ratio;                  // Playback ratio (1<<24 = 1.0x)
  bool isFinished;
  bool gated;
  int16_t loopCount;              // -1 = infinite
  int32_t loopFade;               // Crossfade length for loops
  InterpolationTypes interpolationType;
};
```

**Interpolation Types:** `Sinc` (default/high quality), `Linear`, `ZOHAA`, `ZeroOrderHold`

Function pointers are selected for all combinations of stereo/mono, float/int16, loop modes:
```cpp
GeneratorFPtr GetFPtrGeneratorSample(bool isStereo, bool isFloat,
                                     bool loopActive, bool loopForward,
                                     bool loopWhileGated);
```

**Playback ratio calculation:**
```
ratio = (sample_rate / engine_sample_rate) * 2^(pitch_semitones / 12)
```

---

## 8. Processors (`dsp/processor/`)

**ProcessorStorage:**
```cpp
struct ProcessorStorage {
  ProcessorType type;
  float floatParams[9];
  int32_t intParams[5];
  uint32_t unstreamed;
};
```

**ProcessorType categories:**
- **Filters**: CytomicSVF, StaticPhaser, SurgeBiquads, K35, diodeladder, vintageladder
- **Modulation**: Tremolo, Phaser, Chorus, Flanger, AutoWah
- **EQ**: 3-band parametric, 6-band, morph, tilt
- **Delay/Reverb**: Simple delay, lifted reverb
- **Distortion**: BitCrusher, Waveshaper, TreeMonster
- **Special**: RingMod, FreqShift, Stereotool, GainMatrix, Compressor, Widener

**Processor placement in signal flow:**
- Zone processors (4): voice-scope — one instance per voice
- Group processors (4): group-scope — shared across all voices in group
- Part processors (4): bus-level effects
- Bus processors (4): main, parts, aux buses

**Oversampling:** Groups support optional 2x oversampling controlled by `Group::outputInfo.oversample`.

---

## 9. Modulation Subsystem

### Voice Modulation Matrix (`voice_matrix.h`)

18 rows per zone. Sources: LFOs, envelopes, pitch bend, velocity, random, step sequencer, phasors.
Targets: pitch, pan, amplitude, processor parameters, zone mapping, envelope timing.

```cpp
struct SourceIdentifier {
  char gid[4];   // 'lfo ', 'envg', 'phsr', 'rand', 'envf', 'ntrk', 'pben', 'aftt'
  uint32_t index;
};
struct TargetIdentifier {
  char gid[4];   // 'zmap', 'zout', 'proc', 'lfo ', 'envg', 'self'
  char id[4];    // 'ptof', 'pan ', 'ampl', 'cut ', 'res '
  uint32_t index;
};
```

### Modulation Source Types

| Type | Storage | Notes |
|------|---------|-------|
| `StepLFO` | `StepLFOStorage` | Quantized step-based (sst-basic-blocks) |
| `CurveLFO` | `CurveLFOStorage` | Waveform-based (sine/tri/saw/square) |
| `EnvLFO` | `EnvLFOStorage` | Envelope-shaped LFO (AHDSR + rate + loop) |
| `Phasor` | `PhasorStorage` | Sawtooth ramp, SONGPOS or VOICEPOS sync |
| `Random` | `RandomStorage` | Uniform, bipolar, normal, ternary |
| `EnvFollower` | `EnvFollowerStorage` | Tracks pre/post-processor audio level |
| MIDI Tracking | — | Velocity, key, channel pressure, MPE |

### HasModulators Pattern

Both Group and Voice inherit from `HasModulators<T, EGCount>`:
```cpp
template<typename T, size_t EGCount>
struct HasModulators {
  std::array<LFOStorage, lfosPerZoneOrGroup> lfos;
  std::array<AdsrStorage, EGCount> adsr;
  std::array<CurveLFOStorage, lfosPerZoneOrGroup> curveLFOs;
  std::array<EnvLFOStorage, lfosPerZoneOrGroup> envLFOs;
  std::array<StepLFOStorage, lfosPerZoneOrGroup> stepLFOs;
  std::array<PhasorStorage, phasorsPerZoneOrGroup> phasors;
  std::array<RandomStorage, randomsPerZoneOrGroup> randoms;
  std::array<EnvFollowerStorage, envFollowersPerZoneOrGroup> envFollowers;
  Matrix modMatrix;
};
```

---

## 10. Sample Loading and Management

### Sample Data Structure (`sample/sample.h`)

```cpp
struct Sample {
  std::string displayName;
  std::string compoundSourceDetails;  // "Preset:Instrument:Region" for sub-samples

  void *sampleData[2];               // L/R channel pointers
  uint8_t channels;                  // 1 or 2
  uint32_t sampleLengthPerChannel;
  uint32_t sample_rate;
  enum BitDepth { BD_I16, BD_F32 } bitDepth;

  struct {
    char key_low, key_high, key_root;
    char vel_low, vel_high;
    unsigned int loop_start, loop_end;
    bool rootkey_present, key_present, vel_present, loop_present;
    int n_slices, *slice_start, *slice_end, n_beats;
  } meta;

  bool isMissingPlaceholder;
};
```

**Supported formats (Sample::SourceType):**
WAV, FLAC, MP3, AIFF, SF2, GIG, EXS, SFZ, Kontakt multisample, SCXT part/multi

### Sample Manager (`sample/sample_manager.h`)

```cpp
std::optional<SampleID> loadSampleByPath(const fs::path &);
std::optional<SampleID> loadSampleFromSF2(const fs::path &, sf2::File *, int preset, int inst, int region);
std::optional<SampleID> loadSampleFromGIG(const fs::path &, gig::File *, int preset, int inst, int region);
void purgeUnreferencedSamples();
void addIdAlias(const SampleID &from, const SampleID &to);
```

- Internal registry: `unordered_map<SampleID, shared_ptr<Sample>>`
- Recursive mutex (`mapMutex`) guards the map
- Loads on serialization thread; audio thread reads only (after load)

### Zone Variant System

```cpp
struct Zone::SingleVariant {
  bool active;
  SampleID sampleID;
  int64_t startSample, endSample;
  int64_t startLoop, endLoop;
  dsp::InterpolationTypes interpolationType;
  PlayMode playMode;               // NORMAL, ONE_SHOT, ON_RELEASE
  bool loopActive, playReverse;
  LoopMode loopMode;               // LOOP_DURING_VOICE, LOOP_WHILE_GATED, LOOP_COUNT
  LoopDirection loopDirection;     // FORWARD_ONLY, ALTERNATE_DIRECTIONS
  int loopCountWhenCounted;
  int64_t loopFade;
  float normalizationAmplitude;
  float pitchOffset;               // Semitones
  float amplitude, pan;
};

struct Zone::Variants {
  std::array<SingleVariant, 16> variants;
  VariantPlaybackMode variantPlaybackMode;  // FORWARD_RR, TRUE_RANDOM, RANDOM_NOREPEAT
};
```

---

## 11. Browser and Database

### Browser (`browser/browser.h`)

```cpp
struct Browser {
  fs::path userDirectory;         // Documents/ShortCircuit XT
  fs::path patchIODirectory;      // user/Patches

  std::vector<indexedRootPath_t> getRootPathsForDeviceView() const;
  void addRootPathForDeviceView(const fs::path &, bool indexed, ...);
  void reindexLocation(const fs::path &);

  static bool isLoadableFile(const fs::path &);
  static bool isLoadableSingleSample(const fs::path &);
  static bool isLoadableMultiSample(const fs::path &);
  static std::vector<sample::compound::CompoundElement> expandForBrowser(const fs::path &);
};
```

- **Single-sample files**: WAV, FLAC, MP3, AIFF — direct playback
- **Multi-sample files**: SF2, GIG, EXS, SFZ — requires `expandForBrowser()` to list instruments

### BrowserDB (`browser/browser_db.h`)

SQLite database for fast search; background `WriterWorker` thread for scanning:
```cpp
void addRemoveBrowserLocation(const fs::path &, bool index, bool add);
void reindexLocation(const fs::path &);
int numberOfJobsOutstanding() const;
```

---

## 12. Patch IO (`patch_io/patch_io.h`)

**Save Styles:**
| Style | Description |
|-------|-------------|
| `NO_SAMPLES` | SCM/SCP with external sample references |
| `WITH_COLLECTED_SAMPLES` | Copy samples to directory, relative paths |
| `AS_MONOLITH` | Embed all samples in SCM/SCP (RIFF container) |
| `AS_SFZ` | Export as SFZ text file with samples |

**Core Functions:**
```cpp
bool saveMulti(const fs::path &, Engine &, SaveStyles);
bool loadMulti(const fs::path &, Engine &);
bool savePart(const fs::path &, Engine &, int part, SaveStyles);
bool loadPartInto(const fs::path &, Engine &, int part);
std::unordered_map<SampleID, fs::path> collectSamplesInto(const fs::path &, const Engine &, int part);
```

**File format:** RIFF/WAVE container. Streaming version: `currentStreamingVersion = 0x2026'03'08` (date-based).

**Streaming Guards:**
```cpp
engine::Engine::StreamGuard sg(engine::Engine::FOR_PART);  // or DAW, MULTI
json::unstreamEngineState(engine, jsonString);
```

---

## 13. Shared UI Memory State

Allows UI to read real-time playback state without locks:
```cpp
struct Engine::SharedUIMemoryState {
  std::array<std::array<std::atomic<float>, 2>, busCount> busVULevels;
  std::atomic<int32_t> voiceCount;
  struct VoiceDisplayStateItem {
    std::atomic<bool> active;
    std::atomic<size_t> part, group, zone, sample;
    std::atomic<int64_t> samplePos, midiNote, midiChannel;
    std::atomic<bool> gated;
  } voiceDisplayItems[512];
  struct TransportDisplayState {
    std::atomic<double> tempo, hostpos, timepos;
    std::atomic<int> tsnum, tsden;
  } transportDisplay;
};
```

Used for waveform displays and voice activity indicators in the UI (VU meters, sample position overlay).

---

## 14. ID System

```cpp
struct EngineID  { uint32_t id; };
struct PatchID   { static PatchID next(); };
struct PartID    { static PartID next(); };
struct GroupID   { static GroupID next(); };
struct ZoneID    { static ZoneID next(); };
struct SampleID  { static SampleID next(); };

// Zone path for voice→zone association without pointers:
struct Engine::pathToZone_t {
  size_t part, group, zone;
  int16_t channel, key;
  int32_t noteid;
};
```

---

## 15. Threading Notes

**Audio Thread:**
- Calls `Engine::processAudio()` per block
- No allocation, no locks
- Reads (never writes) sample data after load
- Lock-free ring buffer for serialization→audio communication

**Serialization Thread:**
- Holds `modifyStructureMutex` when mutating patch structure
- Loads samples via SampleManager
- Streams/unstreams patches
- 50ms loop or condition variable wake

**Rule:** Never lock on audio thread. Never allocate on audio thread. Never call `std::string` or similar on audio thread.

---

## 16. Logging (debug only)

```cpp
namespace scxt::log {
  static constexpr bool voiceLifecycle{false};
  static constexpr bool sampleLoadAndPurge{false};
  static constexpr bool groupTrigggers{false};
  static constexpr bool undoRedo{false};
}
SCLOG_IF(flag, message);  // conditional log macro
```

**Always leave all log flags `false` when committing.**

---

## 17. Quick Reference: Key Methods

| Class | Method | Purpose |
|-------|--------|---------|
| `Engine` | `processAudio()` | Main audio loop per block |
| `Engine` | `processNoteOnEvent(...)` | MIDI note on → voice creation |
| `Engine` | `findZone(...)` | Search Part→Group→Zone hierarchy |
| `Patch` | `process(Engine &)` | Accumulate all parts → buses |
| `Voice` | `process()` | Generate sample, apply modulators/effects |
| `Voice` | `initiateGlide(newKey)` | Start portamento |
| `Voice` | `initializeGenerator()` | Setup generator state from zone |
| `SampleManager` | `loadSampleByPath(path)` | Load WAV/FLAC/MP3 |
| `SampleManager` | `loadSampleFromSF2(...)` | Extract sample from SF2 |
| `SampleManager` | `purgeUnreferencedSamples()` | Memory cleanup |
| `Browser` | `expandForBrowser(path)` | List instruments in SF2/GIG/EXS |
| `BrowserDB` | `reindexLocation(path)` | Scan directory for samples |
| `Engine` | `loadSampleIntoZone(...)` | Load sample into specific zone variant |