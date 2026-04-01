---
name: sst-voicemanager
description: Reference for the sst-voicemanager library. Covers voice lifecycle, data structures, play modes (poly/mono/legato/piano), voice stealing, mono priority, polyphony groups, continuation data, MPE, MIDI routing, and the test infrastructure. Use before making any changes to this library.
user-invocable: true
trigger: |
  Use when the user wants to modify, extend, or debug sst-voicemanager code,
  add tests, change voice stealing behaviour, alter play modes, or understand
  the responder contract.
---

# sst-voicemanager Reference

**Project root:** `/Users/paul/dev/music/sst/sst-voicemanager`
**Build dir:** `cmake-build-debug/` (CMake + Ninja, C++20, header-only library)
**Build command:** `ninja -C cmake-build-debug sst-voicemanager-test`
**Run tests:** `./cmake-build-debug/sst-voicemanager-test`
**Test framework:** Catch2 (amalgamated, in `tests/libs/catch2/`)
**99 test cases, 4228 assertions — all pass.**

---

## Architecture in One Paragraph

`VoiceManager<Cfg, Responder, MonoResponder>` is a header-only template class. The **Cfg** trait sets `maxVoiceCount` (physical pool size) and `voice_t` (the synth's voice struct). The **Responder** handles per-voice lifecycle (create, move, terminate, release, retrigger, expression routing). The **MonoResponder** handles channel-wide MIDI (pitch bend, CC, channel pressure). Voice state is tracked internally in `VoiceManager::Details::VoiceInfo[maxVoiceCount]`. The voice manager never owns voices — it only holds `voice_t*` cookies returned by the responder. Voice end is communicated back via a callback registered with `setVoiceEndCallback`.

---

## File Map

```
include/sst/voicemanager/
├── voicemanager.h              — Public API, enums, template declaration
├── voicemanager_impl.h         — Full implementation (~1450 lines, included at bottom of .h)
├── voicemanager_constraints.h  — Concept/static_assert checks for Responder interface
└── midi1_to_voicemanager.h     — Thin MIDI-1 byte-stream dispatcher (applyMidi1Message)

tests/
├── test_player.h               — TestPlayer<N, doLog> mock synth + all test macros
├── basic.cpp                   — Instantiation smoke tests
├── basic_poly.cpp              — Poly note on/off, sustain, allNotesOff, allSoundsOff,
│                                  heldMIDIKeyByChannel state verification
├── mono_playback.cpp           — MONO_NOTES retrigger modes, duophonic, sustain
├── legato_playback.cpp         — MONO_LEGATO move/retrigger, all release priorities
├── piano_mode.cpp              — PIANO repeated-key mode, sustain interaction
├── stealing_priorities.cpp     — OLDEST/HIGHEST/LOWEST stealing within a group
├── stealing_maxvoice.cpp       — Physical pool limit (Cfg::maxVoiceCount) exhaustion
├── stealing_groups.cpp         — Multi-group limits, group independence, delayed termination
├── priority_mono.cpp           — MonoPriorityMode: LATEST/HIGHEST/LOWEST win conditions
│                                  for MONO_LEGATO and MONO_NOTES, sustain interaction
├── mpe_tests.cpp               — MPE dialect: per-channel bend/pressure/timbre routing,
│                                  global channel behaviour, mpeTimbreCC constant
├── routing_params.cpp          — Note expressions, poly/mono param modulation, poly AT
├── midi1_to_vm.cpp             — applyMidi1Message byte-level dispatcher
├── note_ids.cpp                — Note ID stack in poly and mono modes
├── voice_ids.cpp               — Voice ID persistence across legato/piano/mono retrigger
├── continuation_data.cpp       — HasVoiceContinuationData<Cfg> paths (ContTestPlayer + tests)
└── multi_port.cpp              — Port isolation, sustain per-port, mono cross-port moves
```

---

## Public API (`voicemanager.h`)

### Note events
```cpp
bool processNoteOnEvent(int16_t port, int16_t channel, int16_t key,
                        int32_t noteid, float velocity, float retune);
void processNoteOffEvent(int16_t port, int16_t channel, int16_t key,
                         int32_t noteid, float velocity);
```

### MIDI routing
```cpp
void updateSustainPedal(int16_t port, int16_t channel, int8_t level);
void routeMIDIPitchBend(int16_t port, int16_t channel, int16_t pb14bit);
void routeMIDI1CC(int16_t port, int16_t channel, int8_t cc, int8_t val);
void routePolyphonicAftertouch(int16_t port, int16_t channel, int16_t key, int8_t pat);
void routeChannelPressure(int16_t port, int16_t channel, int8_t pat);
void routeNoteExpression(int16_t port, int16_t channel, int16_t key,
                         int32_t noteid, int32_t expression, double value);
void routePolyphonicParameterModulation(int16_t port, int16_t channel, int16_t key,
                                        int32_t voiceid, uint32_t parameter, double value);
void routeMonophonicParameterModulation(int16_t port, int16_t channel, int16_t key,
                                        uint32_t parameter, double value);
```

### Lifecycle control
```cpp
void allNotesOff();   // MIDI CC 123: release all gated voices
void allSoundsOff();  // MIDI CC 120: terminate all voices immediately
void allSoundsOffMatching(std::function<bool(voice_t*)>);  // selective terminate
```

### Configuration
```cpp
void setPlaymode(uint64_t groupId, PlayMode pm, uint64_t features = 0);
void setPolyphonyGroupVoiceLimit(uint64_t groupId, int32_t limit);
void setStealingPriorityMode(uint64_t groupId, StealingPriorityMode pm);
void setMonoPriorityMode(uint64_t groupId, MonoPriorityMode pm);
void guaranteeGroup(uint64_t groupId);  // ensure group exists with defaults
```

### Voice counting
```cpp
size_t getVoiceCount() const;        // total (gated + releasing)
size_t getGatedVoiceCount() const;   // gated only; NOTE: sustain-held voices are still gated=true
```

### Public data members
```cpp
MIDI1Dialect dialect;                    // MIDI1 (default) or MIDI1_MPE
RepeatedKeyMode repeatedKeyMode;         // MULTI_VOICE (default) or PIANO
int8_t mpeGlobalChannel{0};             // MPE global/master channel
static constexpr int8_t mpeTimbreCC{74}; // MPE timbre CC (constant, not settable)
std::array<std::array<bool, 128>, 16> heldMIDIKeyByChannel; // [channel][key] held state
```

---

## Key Enumerations

### PlayMode
| Value | Meaning |
|-------|---------|
| `POLY_VOICES` | Standard polyphony; voice limits enforced per group |
| `MONO_NOTES` | Single-note-at-a-time regardless of voice count per note |

### MonoPlayModeFeatures (bit flags, passed as `uint64_t features`)
| Flag | Meaning |
|------|---------|
| `MONO_RETRIGGER` | New keypress → new voice |
| `MONO_LEGATO` | New keypress → move existing voice (no new voice) |
| `ON_RELEASE_TO_LATEST` | On key release, return to most recently pressed held key |
| `ON_RELEASE_TO_HIGHEST` | Return to highest held key |
| `ON_RELEASE_TO_LOWEST` | Return to lowest held key |
| `NATURAL_MONO` | `MONO_RETRIGGER \| ON_RELEASE_TO_LATEST` |
| `NATURAL_LEGATO` | `MONO_LEGATO \| ON_RELEASE_TO_LATEST` |

### StealingPriorityMode
Controls which voice is evicted in **poly mode** when the group or pool limit is hit.

| Value | Steals |
|-------|--------|
| `OLDEST` | Lowest `voiceCounter` (chronological) — default |
| `HIGHEST` | Highest MIDI key number |
| `LOWEST` | Lowest MIDI key number |

Stealing always prefers **ungated (releasing)** voices before gated ones, regardless of priority mode.

### MonoPriorityMode
Controls which note **wins** in **MONO_NOTES / MONO_LEGATO** when a new note-on arrives while a voice is already playing. Separate from StealingPriorityMode.

| Value | Wins when |
|-------|-----------|
| `LATEST` | Always — new note always takes over (default) |
| `HIGHEST` | New key is strictly higher than the current voice's key |
| `LOWEST` | New key is strictly lower than the current voice's key |

When a new note does not win, it is **still tracked in held-key state** so that `ON_RELEASE_TO_*` logic moves the voice correctly when the current note is released. No new voice is created and `discardHostVoice(noteid)` is called.

### MIDI1Dialect
| Value | Meaning |
|-------|---------|
| `MIDI1` | Standard MIDI; sustain pedal is per-channel |
| `MIDI1_MPE` | MPE; notes get per-channel pitch bend / pressure / timbre |

---

## Internal Data Structures (`voicemanager_impl.h`)

### VoiceInfo (one per physical slot)
```cpp
int16_t port, channel, key;  // current note coordinates
int32_t noteId;              // current note's host ID (top of noteIdStack when gated)
int32_t voiceId;             // original voice ID — stable across legato/piano moves
int16_t originalPort, originalChannel, originalKey;  // coordinates at voice creation

std::array<int32_t, 256> noteIdStack;  // stack for stacked mono/legato note IDs
size_t noteIdStackPos;

int64_t voiceCounter;    // monotonic creation order (used for OLDEST stealing)
int64_t transactionId;   // all voices from one processNoteOnEvent share this

bool gated;              // key is currently physically held (also true when gatedDueToSustain)
bool gatedDueToSustain;  // held only because sustain pedal is down

uint64_t polyGroup;
typename Cfg::voice_t* activeVoiceCookie;  // nullptr = slot is free
```

**Important:** `gated` remains `true` while the sustain pedal holds a voice. `getGatedVoiceCount()` counts these. A voice is fully ungated only after the sustain pedal releases it.

### IndividualKeyState (per port × channel × key × polyGroup)
```cpp
int64_t transaction;       // transactionId when this key was pressed
float inceptionVelocity;   // velocity at initial press
bool heldBySustain;        // only held because of sustain
```
Stored in `keyStateByPort: unordered_map<port, array<array<unordered_map<groupId, IndividualKeyState>, 128>, 16>>`.

### Per-group state maps (keyed by `uint64_t groupId`)
- `polyLimits` — voice limit (default: `maxVoiceCount`)
- `usedVoices` — current count
- `stealingPriorityMode` — default `OLDEST`
- `monoPriorityMode` — default `LATEST`
- `playMode`
- `playModeFeatures`

---

## Voice Lifecycle (detailed)

### processNoteOnEvent flow
1. Set `heldMIDIKeyByChannel[channel][key] = true`
2. **PIANO mode check**: if key was held but ungated (sustain-held), retrigger via `retriggerVoiceWithNewNoteID()` instead of creating new voice
3. Call `responder.beginVoiceCreationTransaction(voiceBeginWorkingBuffer, ...)` → synth sets `polyphonyGroup` for each voice slot; returns voice count N
4. For each poly group in the transaction:
   - If group is `MONO_NOTES` and a voice already exists → check `MonoPriorityMode`:
     - If new note wins: LEGATO calls `moveVoice()` / `moveAndRetriggerVoice()`; RETRIGGER terminates old voice
     - If new note does not win: set instruction to `SKIP`, call `discardHostVoice(noteid)`, key state is still recorded
   - Else calculate free slots: `min(groupLimit - groupUsed, maxVoiceCount - totalUsed)`
   - Steal as needed using `StealingPriorityMode` (see stealing below)
5. Call `responder.initializeMultipleVoices(N, instructionBuffer, initBuffer, ...)` → synth creates voices, populates `initBuffer[i].voice`
6. For each created voice, populate a VoiceInfo slot; push noteId onto stack
7. Replay cached pitch bend and CC values to new voice
8. Call `responder.endVoiceCreationTransaction()`
9. Increment `mostRecentTransactionID`

### processNoteOffEvent flow
1. Set `heldMIDIKeyByChannel[channel][key] = false`
2. For each matching VoiceInfo:
   - **MONO_NOTES group**: check `anyKeyHeldFor()` for other held keys
     - If other key held and LEGATO: add to `retriggerGroups`, continue to `doMonoRetrigger`
     - If other key held and RETRIGGER (with sustain): terminate voice, add to `retriggerGroups`
     - If other key held and RETRIGGER (no sustain): terminate voice, add to `retriggerGroups`
     - If sustain on and no other key: mark `gatedDueToSustain = true` (gated stays true)
     - Else: `releaseVoice()`
   - **POLY_VOICES group**: if sustain on → `gatedDueToSustain = true`; else `releaseVoice()`
3. Remove key from `keyStateByPort`
4. Call `doMonoRetrigger()` for any groups in `retriggerGroups`

### Voice stealing (poly mode)
Located in `findNextStealableVoiceInfo()` + stealing loop in `processNoteOnEvent()`.
- `voicesToSteal = max(0, voicesNeeded - freeSlots)` where freeSlots considers both group limit and physical pool
- Preference: **ungated** voices before **gated** ones
- Within each tier, apply `StealingPriorityMode`
- **Transaction cohesion**: when a voice is stolen, ALL voices sharing its `transactionId` are stolen together — ensures multi-voice notes (keys > 72 in TestPlayer) are always stolen as a unit
- Global physical stealing (pool full): uses `findNextStealableVoiceInfo(0, OLDEST, ignoreGroup=true)` — always OLDEST regardless of group policy

### Mono retrigger (`doMonoRetrigger`)
1. Scan `keyStateByPort` for other held keys in the same group
2. Select best key per `ON_RELEASE_TO_LATEST / HIGHEST / LOWEST`
3. If LEGATO:
   - If currently gated or gatedDueToSustain: `moveVoice()` (no new voice)
   - If currently releasing: `moveAndRetriggerVoice()` (re-gates the releasing voice)
4. If RETRIGGER:
   - `terminateVoice()` on current
   - `beginVoiceCreationTransaction()` → `initializeMultipleVoices()` for new key
   - Passes `continuationData` if `HasVoiceContinuationData<Cfg>`

### Sustain pedal
- `sustainOn[channel]` tracks state per channel
- On sustain release: all `gatedDueToSustain` voices are released/terminated
- MONO group: additionally triggers `doMonoRetrigger()` to switch to any still-held key

---

## Continuation Data

Optional feature. Enabled if `Cfg` defines `continuationData_t`:
```cpp
concept HasVoiceContinuationData = requires { typename Cfg::continuationData_t; };
```
When stealing or mono-retriggering, the voice manager calls `responder.getContinuationData(oldVoice*)` and stores the result in `VoiceInitInstructionsEntry::continuationData`. The synth uses this to carry state (pitch, filter state, etc.) across voice reuse. If `Cfg` does not define `continuationData_t`, the `continuationData` field is `int` and the stealing path writes the old key value into it (harmless placeholder).

---

## Responder Interface Contract (`voicemanager_constraints.h`)

The Responder must provide:

```cpp
// Voice creation lifecycle
void setVoiceEndCallback(std::function<void(voice_t*)>);
int  beginVoiceCreationTransaction(VoiceBeginBufferEntry<Cfg>::buffer_t&, port, ch, key, noteid, vel);
int32_t initializeMultipleVoices(int32_t count,
    const VoiceInitInstructionsEntry<Cfg>::buffer_t& instructions,
    VoiceInitBufferEntry<Cfg>::buffer_t& initBuffer,
    port, channel, key, noteId, velocity, retune);  // returns voices actually created
void endVoiceCreationTransaction(port, ch, key, noteid, vel);

// Voice control
void terminateVoice(voice_t*);
void releaseVoice(voice_t*, float velocity);
void retriggerVoiceWithNewNoteID(voice_t*, int32_t noteid, float velocity); // PIANO mode
void moveVoice(voice_t*, port, ch, key, vel);                               // LEGATO
void moveAndRetriggerVoice(voice_t*, port, ch, key, vel);                   // LEGATO on release
void discardHostVoice(int32_t voiceId);

// Expression / modulation routing
void setNoteExpression(voice_t*, int32_t expression, double value);
void setVoicePolyphonicParameterModulation(voice_t*, uint32_t param, double value);
void setVoiceMonophonicParameterModulation(voice_t*, uint32_t param, double value);
void setPolyphonicAftertouch(voice_t*, int8_t value);
void setVoiceMIDIMPEChannelPitchBend(voice_t*, uint16_t pb14bit);
void setVoiceMIDIMPEChannelPressure(voice_t*, int8_t pressure);
void setVoiceMIDIMPETimbre(voice_t*, int8_t timbre);

// Optional (only called if Cfg has continuationData_t):
continuationData_t getContinuationData(voice_t*);
```

The MonoResponder must provide:
```cpp
void setMIDIPitchBend(int16_t channel, int16_t pb14bit);
void setMIDI1CC(int16_t channel, int16_t cc, int8_t val);
void setMIDIChannelPressure(int16_t channel, int16_t pressure);
```

---

## TestPlayer Mock (`tests/test_player.h`)

`TestPlayer<N, doLog>` — implements both Responder and MonoResponder.

Key behaviours:
- Keys ≤ 72 → 1 voice per note; keys > 72 → 3 voices per note (`beginFn` returns 1 or 3)
- Released voice has `releaseCountdown = 5`; `process()` decrements it; at 0 calls `voiceEndCallback`
- `terminateInstantly = true` by default: `terminateVoice()` calls callback and clears the voice struct immediately; set to `false` for delayed-termination tests
- `polyGroupForKey`: optional `std::function<uint64_t(int16_t key)>` to assign groups

**Test helper macros** (defined in test_player.h):
```cpp
REQUIRE_NO_VOICES
REQUIRE_VOICE_COUNTS(total, gated)
REQUIRE_VOICE_MATCH(count, predicate)   // e.g. REQUIRE_VOICE_MATCH(1, v.key() == 60)
REQUIRE_VOICE_MATCH_FN(count, lambda)
```

**TestPlayer subclasses** for multi-group scenarios:
- `TwoGroupsEveryKey`: each note → 2 voices in groups 0 and 1
- `ThreeGroupsEveryKey`: each note → 3 voices in groups 0, 1, 2

---

## MPE Behaviour

Set `vm.dialect = MIDI1Dialect::MIDI1_MPE`.
- `mpeGlobalChannel` (default 0) is treated as a standard MIDI-1 channel; notes on it use mono-responder routing, not per-voice MPE routing
- Each note on channel N (N ≠ global) gets per-voice routing for: pitch bend, channel pressure, CC 74 (timbre; constant `mpeTimbreCC = 74`)
- When a new gated voice exists on a channel, MPE messages route only to gated voices on that channel (not releasing voices)
- Pitch bend and CC caching (`lastPBByChannel`, `midiCCCache`) is replayed to new voices on note-on

---

## CC / Pitch Bend Replay on Note-On

When `processNoteOnEvent` creates voices, after `initializeMultipleVoices()` it replays:
1. `lastPBByChannel[channel]` via `monoResponder.setMIDIPitchBend()` (non-zero only)
2. All non-zero entries in `midiCCCache[channel]` via `monoResponder.setMIDI1CC()`

This ensures new voices hear the current controller state.

---

## Note ID vs Voice ID

| | Note ID | Voice ID |
|--|---------|---------|
| **Purpose** | Identifies the musical note event (host-assigned) | Identifies the voice slot (assigned at creation) |
| **Poly mode** | Same as voice ID while gated | Same as note ID |
| **Legato mode** | New host note ID per press; stacked in `noteIdStack` | Stable across moves; voice keeps original ID |
| **Piano mode** | New ID on retrigger | Updated to new note ID on retrigger |
| **Routing** | `routeNoteExpression` uses note ID (matches top of stack) | `routePolyphonicParameterModulation` uses voice ID |

The `noteIdStack` (size 256) accumulates note IDs as keys are pressed in legato mode. `matches()` searches the entire stack when matching by note ID.

---

## Test Coverage

### Well-covered areas
- Polyphonic note on/off, voice counting, sustain pedal (all variants)
- `heldMIDIKeyByChannel` state including spurious note-off and double note-on edges
- MONO_NOTES retrigger with all three release priorities, sustain interaction
- MONO_LEGATO with move, retrigger-on-release, all release priorities, sustain interaction
- MonoPriorityMode (LATEST/HIGHEST/LOWEST) for both MONO_NOTES and MONO_LEGATO, including sustain
- Duophonic (two independent mono groups)
- Piano mode (retrigger vs multi-voice, sustain interaction)
- Voice stealing: OLDEST/HIGHEST/LOWEST; multi-voice transaction cohesion; group limits; global pool limit
- Delayed termination
- MPE routing (bend, pressure, timbre per channel, global channel, mpeTimbreCC constant)
- Parameter routing (note expression, poly AT, poly param mod, mono param mod)
- Note ID stack in poly and mono modes (including 128-key legato smoke test)
- Voice ID persistence in legato, piano, mono modes
- MIDI1 byte-stream dispatcher (applyMidi1Message)
- Continuation data flow through mono stealing and doMonoRetrigger
- Multi-port isolation: poly independence, sustain per-port, mono cross-port moves

### Remaining coverage gaps

1. **`allSoundsOffMatching` (predicate version)** — `allSoundsOff()` is tested but the predicate overload has no test. Should verify it terminates only matching voices and leaves others alive.

2. **CC / pitch bend replay on new voice creation** — The implementation replays cached `lastPBByChannel` and `midiCCCache` to newly created voices. No test verifies that a new note arriving after a CC/PB gets the correct initial state.

3. **Piano mode + voice stealing** — What happens when PIANO mode is active and the physical pool is full when a repeated key arrives? The retrigger path and stealing path may interact.

4. **Note ID stack overflow** — The stack is fixed at 256 entries. Pressing 257 distinct keys in legato mono mode would overflow. No test verifies graceful handling.