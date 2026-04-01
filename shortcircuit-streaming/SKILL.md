---
name: shortcircuit-streaming
description: Reference for ShortCircuit XT serialization and messaging (src/scxt-core/json/, src/scxt-core/messaging/). Covers taocpp/json trait patterns, SC_DESCRIBE, c2s/s2c message pairs, three-thread architecture, and how to add new parameters or messages.
user-invocable: true
trigger: |
  Use when adding parameters, messages, streaming traits, or working on the messaging/serialization layer in src/scxt-core/json/ or src/scxt-core/messaging/.
---

# ShortCircuit XT Streaming, Serialization & Messaging Reference

## Overview

ShortCircuit XT uses a sophisticated three-thread architecture to handle communication between the audio engine, serialization thread, and UI/client. This document covers the complete serialization system including taocpp/json trait patterns, parameter metadata, message passing, and how to extend each subsystem.

**Key Files:**
- JSON Streaming: `src/scxt-core/json/`
- Messaging: `src/scxt-core/messaging/`
- Message Categories: `src/scxt-core/messaging/client/`
- Parameter Metadata: `src/scxt-core/datamodel/metadata_detail.h`

---

## 1. Three-Thread Architecture

### Threading Model

The engine operates with three independent threads that communicate via lock-free data structures and mutexes:

**1. Audio Thread**
- Runs `Engine::process()` continuously
- Real-time safe: no allocations, only lock-free queues
- Produces state updates (note on/off, macro changes, processor refreshes)
- Consumes commands from serialization thread (parameter changes, structure modifications)

**2. Serialization Thread**
- Runs `MessageController::runSerialization()` loop
- Can allocate memory and use standard mutexes
- Bridges audio thread and client thread
- Drains audio→serialization queue every 50ms or on wakeup
- Processes client messages and executes them on audio thread via callbacks
- Converts audio state updates to JSON and sends to client

**3. Client Thread (UI)**
- Can be any thread (UI, HTTP server, headless)
- Sends JSON commands to serialization thread
- Receives JSON state updates and metadata
- No direct access to engine memory

### Message Flow

```
Client Thread                Serialization Thread           Audio Thread
     |                              |                            |
     | JSON c2s message            |                             |
     +---> clientToSerializationQueue                           |
     |                              | drains queue               |
     |                              | locks modifyStructureMutex |
     |                              | executes message           |
     |                              |---> scheduleAudioThreadCallback()
     |                              |                            |
     |                              |     (lock-free ring buffer)
     |                              |---> serializationToAudioQueue
     |                              |                            |
     |                              |                            | process()
     |                              |                            | drains serializationToAudio
     |                              |                            | executes function
     |                              |                            | sends updates back
     |                              |     (lock-free ring buffer)|
     |                              |<--- audioToSerializationQueue
     | JSON s2c message             |<--- (wakes serialization thread)
     |<--- (via callback function)  |
     |                              |
```

**Key Data Structures:**
- `serializationToAudioQueue`: `SimpleRingBuffer<SerializationToAudio, 1024>` (lock-free)
- `audioToSerializationQueue`: `SimpleRingBuffer<AudioToSerialization, 1024*16>` (lock-free)
- `clientToSerializationQueue`: `std::queue<string>` (mutex + condition_variable protected)
- `engine.modifyStructureMutex`: Protects engine structure during serialization thread access

---

## 2. JSON Serialization System (taocpp/json Traits)

### Base Pattern: SC_STREAMDEF

ShortCircuit uses `taocpp/json` library with custom trait specializations. The fundamental macro is `SC_STREAMDEF`, which defines serialize/deserialize behavior:

```cpp
SC_STREAMDEF(MyType,
    SC_FROM({
        // Serialize: construct JSON object from MyType 't'
        v = {
            {"fieldname", t.fieldname},
            {"otherfield", t.otherfield}
        };
    }),
    SC_TO({
        // Deserialize: populate MyType 'result' from JSON 'v'
        findIf(v, "fieldname", result.fieldname);
        findIf(v, "otherfield", result.otherfield);
    })
)
```

**Breakdown:**
- `SC_FROM`: Lambda receives JSON object `v` and source object `t`. Must set `v` to JSON representation.
- `SC_TO`: Lambda receives JSON `v` and target reference `result`. Must extract values from `v` into `result`.
- Available helpers: `findIf()`, `findOrSet()`, `findEnumIf()`, `addUnlessDefault()`

### Traits File Organization

| File | Covers |
|------|--------|
| `scxt_traits.h` | Base `scxt_traits<T>` template, utility functions |
| `engine_traits.h` | Engine, Part, Group, Zone, Patch, Macro (~900 lines) |
| `modulation_traits.h` | Modulator storage, routing matrices, envelope/LFO |
| `sample_traits.h` | Sample metadata and sample manager state |
| `dsp_traits.h` | DSP parameter storage and processor configuration |
| `datamodel_traits.h` | ParamMetaData serialization |
| `utils_traits.h` | Utility structures and types |
| `selection_traits.h` | Selection manager state |

### Adding a New Streamable Field

**Step 1: Add SC_STREAMDEF to appropriate traits file**

Example: adding a field to `engine::Group`:

```cpp
// In engine_traits.h, find the SC_STREAMDEF(scxt::engine::Group, ...)
SC_STREAMDEF(scxt::engine::Group, SC_FROM({
    // ... existing fields ...
    v["newFieldName"] = from.newFieldName;
}), SC_TO({
    // ... existing fields ...
    findIf(v, "newFieldName", result.newFieldName);
    // OR with explicit default:
    findOrSet(v, "newFieldName", defaultValue, result.newFieldName);
}))
```

**Step 2: Handle Enums with STREAM_ENUM**

For enum fields, use `STREAM_ENUM` macro:

```cpp
// Before the containing type's SC_STREAMDEF:
STREAM_ENUM(engine::Group::PlayMode,
            engine::Group::toStringPlayMode,
            engine::Group::fromStringPlayMode);

// Then in SC_STREAMDEF, reference it normally:
v["playMode"] = from.playMode;  // Automatically uses STREAM_ENUM trait
```

The enum class must implement `toStringXxx` and `fromStringXxx` static functions. See `sc-stream-enum` skill for the full DECLARE_ENUM_STRING pattern.

**Step 3: Optional - DAW-conditional Streaming**

```cpp
SC_FROM({
    if (SC_STREAMING_FOR_DAW) {
        v["dawSpecificField"] = from.dawSpecificField;
    }
})
```

### Utility Functions

| Function | Purpose |
|----------|---------|
| `findIf(v, "key", result.field)` | Extract with fallback to current value |
| `findIf(v, {"old", "new"}, result.field)` | Try multiple keys (backward compat) |
| `findOrSet(v, "key", default, result.field)` | Extract with explicit default |
| `findEnumIf(v, "key", result.field)` | Read int, cast to enum |
| `addUnlessDefault<T>(v, "key", def, from.field)` | Only serialize if non-default |

### Streaming Guards and Context

```cpp
{
    engine::Engine::StreamGuard sg(engine::Engine::FOR_PART);  // or DAW, MULTI
    json::unstreamEngineState(engine, jsonString);
}
```

Guard types: `FOR_PART` (single part), `DAW` (full engine state), `MULTI` (multi-file format).

---

## 3. Parameter Metadata (SC_DESCRIBE)

### Purpose

`SC_DESCRIBE` creates `ParamMetadata` objects describing parameter ranges, scales, display formats, and UI hints — without storing actual values. Used for UI binding and validation.

### Pattern (in `src/scxt-core/datamodel/metadata_detail.h`)

```cpp
SC_DESCRIBE(MyDataType, {
    SC_FIELD(memberVariable, pmd()
        .asPercent()
        .withDefault(0.5)
        .withName("Display Name")
        .withRange(0.f, 1.f)
    );
})
```

### Field Binding Macros

| Macro | Use case |
|-------|----------|
| `SC_FIELD(member, pmd())` | Single field |
| `SC_FIELD_ARRAY(member, N, pmd())` | Array of N identical fields |
| `SC_FIELD_ARRAY_MEMBER(arr, member, N, pmd())` | Field in array of structs |

### ParamMetadata Builder Methods

**Type:**
- `.asInt()`, `.asPercent()` (0..1), `.asPercentBipolar()` (-1..1)
- `.asBool()` / `.asOnOffBool()`
- `.withRange(min, max)`

**Display:**
- `.withName("Name")`, `.withUnits("dB")`
- `.withDefault(val)`
- `.withUnorderedMapFormatting({...})` — enum to string map
- `.withQuantizedInterval(1.f)` — quantization step

**Modulation:**
- `.canTemposync()`, `.canExtend()`, `.canAbsolute()`, `.canDeactivate()`
- `.supportsStringConversion()` — text input support

---

## 4. Client Message System

### Three Message Macro Types

#### CLIENT_TO_SERIAL (C2S)

```cpp
CLIENT_TO_SERIAL(ClassName, c2s_message_id, PayloadType, {
    // executeBody: runs on serialization thread
    // Available: payload, engine, cont (MessageController)
    doSomethingWithPayload(payload, engine, cont);
})
```

#### SERIAL_TO_CLIENT (S2C)

```cpp
SERIAL_TO_CLIENT(ClassName, s2c_message_id, PayloadType, onClientMethod)
// Client must implement: void onClientMethod(const PayloadType &)
```

#### CLIENT_SERIAL_REQUEST_RESPONSE

```cpp
CLIENT_SERIAL_REQUEST_RESPONSE(ClassName, c2s_id, C2SPayload, s2c_id, S2CPayload,
                               executeSerialization, onClientMethod)
```

### Message ID Enumeration

In `client_serial.h` — must be contiguous, ending with `num_` entry:

```cpp
enum ClientToSerializationMessagesIds {
    c2s_register_client,
    // ... existing ...
    c2s_my_new_message,   // <-- add here
    num_ClientToSerializationMessagesIds
};
```

### Payload Types

Payloads must be taocpp/json-serializable:
- Primitives: `int`, `float`, `bool`, `std::string`
- STL: `std::vector<T>`, `std::array<T,N>`, `std::tuple<T1, T2, ...>`
- Custom structs with `SC_STREAMDEF` trait

---

## 5. Key Message Categories

| File | C2S (requests) | S2C (notifications) |
|------|----------------|---------------------|
| `selection_messages.h` | `ApplySelectActions`, `SelectPart` | `SetSelectionState` |
| `enginestatus_messages.h` | `UnstreamEngineState`, `StopSounds`, `RequestEngineStatus` | `EngineStatusUpdate`, `SendActivityNotification` |
| `group_messages.h` | `UpdateGroupOutputFloatValue`, `UpdateGroupTriggerConditions` | `GroupOutputInfoUpdated` |
| `zone_messages.h` | `UpdateZoneOutput`, `UpdateZoneMapping`, `DeleteZone`, `AddSampleToZone` | `ZoneOutputInfoUpdated`, `ZoneMapDisplayData` |
| `group_or_zone_messages.h` | `UpdateZoneOrGroupEGFloatValue`, `UpdateZoneOrGroupModStorage` | `ZoneOrGroupEGStateUpdated` |
| `modulation_messages.h` | `UpdateZoneRoutingRow`, `UpdateGroupRoutingRow` | `UpdateZoneMatrix`, `UpdateGroupMatrix` |
| `processor_messages.h` | `SetSelectedProcessorType`, `UpdateSingleProcessorFloatValue` | `ProcessorMetadataAndData` |
| `macro_messages.h` | `SetMacroValue`, `SetMacroConfiguration` | `MacroValueUpdated` |
| `mixer_messages.h` | `SetBusEffectToType`, `SetBusEffectStorage` | `SendBusEffectFullData` |
| `patch_io_messages.h` | `SaveMulti`, `LoadMulti`, `SavePart`, `LoadPartInto` | `PatchSaveComplete` |
| `browser_messages.h` | `AddBrowserLocation`, `RequestBrowserUpdate` | `RefreshBrowser` |
| `structure_messages.h` | `CreateGroup`, `DeleteGroup`, `MoveZone`, `AddBlankZone` | `SendPGZStructure`, `StructureChangeBroadcast` |

---

## 6. Serialization Thread Lifecycle

**Running Loop** (in `MessageController::runSerialization()`):

1. Acquire lock on `clientToSerializationMutex`
2. Wait on condition_variable with 50ms timeout
3. Release lock
4. If client message: execute under `modifyStructureMutex`
5. Drain `audioToSerializationQueue` while locked
   - Parse each message via `parseAudioMessageOnSerializationThread()`
   - Send updates to client via callback
6. Compress macro updates (batch them)
7. Repeat

**`scheduleAudioThreadCallback()`** — from serialization to audio thread:
```cpp
cont.scheduleAudioThreadCallback(
    [](engine::Engine &e) { /* modify state — runs on audio thread */ },
    [](const engine::Engine &e) { /* serialize back to client — runs on serialization thread */ }
);
```

**`parseAudioMessageOnSerializationThread()` handles:**
- `a2s_structure_refresh`: Send PGZ structure to client
- `a2s_macro_updated`: Add to compression batch
- `a2s_processor_refresh`: Request metadata update
- `a2s_delete_this_pointer`: Cleanup allocation
- `a2s_schedule_sample_purge`: Unload unused samples

---

## 7. Message Implementation Checklist

### Adding a New C2S Message

1. Add enum to `ClientToSerializationMessagesIds` in `client_serial.h`
2. Define payload type (struct with `SC_STREAMDEF`, or tuple/primitive)
3. Add `SC_STREAMDEF` in appropriate `*_traits.h` if needed
4. Implement in `*_messages.h`:
   ```cpp
   CLIENT_TO_SERIAL(MyMessage, c2s_my_message, PayloadType,
                    cont.scheduleAudioThreadCallback([p=payload](auto &e){ /*...*/ }));
   ```
5. Add specialization in `client_serial_impl.h`:
   ```cpp
   template <> struct ClientToSerializationType<c2s_my_message> { typedef MyMessage T; };
   ```

### Adding a New S2C Message

1. Add enum to `SerializationToClientMessageIds`
2. Implement: `SERIAL_TO_CLIENT(MyNotification, s2c_my_notification, PayloadType, onMyNotification);`
3. Add specialization in `client_serial_impl.h`
4. Client implements `void onMyNotification(const PayloadType &)`

### Sending Messages

```cpp
// Client → serialization:
messaging::client::clientSendToSerialization(MyMessage(payload), messageController);

// Serialization → client:
serializationSendToClient(s2c_my_notification, payload, messageController);

// Serialization → audio thread:
cont.scheduleAudioThreadCallback([](auto &e) { /* work */ });
```

---

## 8. Common Pitfalls

| Pitfall | Solution |
|---------|----------|
| Custom payload with no `SC_STREAMDEF` | Add trait to appropriate `*_traits.h` |
| Locking/allocating on audio thread | Never. Use ring buffers and fixed-size payloads |
| Modifying engine structure without lock | All structure changes on serialization thread need `modifyStructureMutex` |
| Missing `ClientToSerializationType<>` specialization | Every enum needs a specialization in `client_serial_impl.h` |
| Old patch formats failing to load | Use `findOrSet()` with sensible defaults; check `SC_UNSTREAMING_FROM_PRIOR_TO()` |

---

## 9. Key Entry Points

| Task | Where |
|------|-------|
| Patch streaming | `json::streamPatch()`, `json::unstreamEngineState()` |
| Message dispatch | `client::serializationThreadExecuteClientMessage()` |
| Client registration | `MessageController::registerClient()` |
| Main coordinator class | `MessageController` in `messaging.h` |
| Parameter descriptors | `ParamMetaData` in `sst-basic-blocks/ParamMetadata.h` |