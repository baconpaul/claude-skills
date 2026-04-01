---
name: shortcircuit-ui
description: Reference for ShortCircuit XT UI layer (src/scxt-plugin/). Covers SCXTEditor structure, panel hierarchy, attachment pattern for wiring controls, sst-jucegui widget catalog, JSON layouts, and the complete workflow for adding a new parameter to the UI.
user-invocable: true
trigger: |
  Use when working on UI code, adding controls, wiring parameters, modifying panels, or working on any code in src/scxt-plugin/.
---

# ShortCircuit XT UI Layer Reference

**Project root:** `/Users/paul/dev/music/shortcircuit-xt`
**UI framework:** JUCE + sst-jucegui
**Editor size:** 1286×816 px fixed
**Key UI source:** `src/scxt-plugin/`
**Widget library:** `libs/sst/sst-jucegui/`

---

## 1. Plugin Architecture & SCXTEditor

`SCXTEditor` (`src/scxt-plugin/app/SCXTEditor.h`) is the root JUCE Component. It:
- Inherits from `WindowPanel`, `DragAndDropContainer`, `ScreenHolder<SCXTEditor>`, `PopupMenuParentMarker`
- Owns a `MessageController &msgCont` — bridge to the engine
- Holds `SCXTEditorDataCache` — local copy of all engine state
- Runs an `IdleTimer` at 60 FPS to drain message queues
- Manages child screen components (EditScreen, MixerScreen, PlayScreen, overlays)

**Key Fields:**
```cpp
messaging::MessageController &msgCont;
SCXTEditorDataCache editorDataCache;
std::unique_ptr<edit_screen::EditScreen> editScreen;
std::unique_ptr<mixer_screen::MixerScreen> mixerScreen;
std::unique_ptr<play_screen::PlayScreen> playScreen;
std::array<std::array<scxt::engine::Macro, macrosPerPart>, numParts> macroCache;
selection::SelectionManager::selectedZones_t allZoneSelections;
std::optional<selection::SelectionManager::ZoneAddress> currentLeadZoneSelection;
int16_t selectedPart{0};
```

---

## 2. The "Dumb Terminal" Pattern

The UI is a **display of engine state, not the source of truth.**

### Message Flow

```
User moves slider
  → attachment fires onGuiValueChanged callback
  → callback calls editor->sendToSerialization(C2S_Message{offset, value})
  → engine processes message, updates state
  → engine sends S2C response with updated payload
  → SCXTEditorResponseHandlers.cpp handler fires
  → handler updates editorDataCache
  → editorDataCache.fireAllNotificationsFor(...) triggers subscriptions
  → attachment.setValueFromModel(newValue) is called
  → widget repaints
```

### Thread Lifecycle

1. SCXTEditor registers itself with MessageController via callback lambda
2. Lambda receives S2C messages (on serialization thread), queues them thread-safely
3. IdleTimer calls `drainCallbackQueue()` on UI thread at 60 FPS
4. `drainCallbackQueue()` dispatches to handler methods

**Never assume a local change succeeded** — always wait for the S2C echo.

---

## 3. Panel Hierarchy

### Screen-Level Organization

```
SCXTEditor (root, 1286×816)
├── HeaderRegion (tabs, transport)
├── EditScreen (MULTI screen — main zone editing)
├── MixerScreen (mixer view)
├── PlayScreen (keyboard/sampling)
├── AboutScreen (overlay)
├── WelcomeScreen (overlay)
└── LogScreen (overlay)
```

### EditScreen Structure (`app/edit-screen/EditScreen.h`)

```
EditScreen
├── PartGroupSidebar (3 tabs: Part, Group, Zone)
├── BrowserPane (sample browser)
├── MacroMappingVariantPane (sample mapping editor)
└── PartEditScreen (template-based content area)
    ├── ZoneOrGroupElements [zone view]
    │   ├── RoutingPane (output routing, amplitude, pan)
    │   ├── LfoPane (LFO modulators)
    │   ├── AdsrPane[2] (envelope generators)
    │   ├── ModPane (modulation matrix)
    │   └── ProcessorPane[4] (FX processors)
    └── ZoneOrGroupElements [group view]  (same structure)
```

**Layout constants:**
```cpp
static constexpr int sideWidths = 196;
static constexpr int edgeDistance = 6;
static constexpr int envHeight = 160;
static constexpr int modHeight = 160;
static constexpr int fxHeight = 176;
```

---

## 4. The Attachment System

Attachments are the **bridge between data and widgets.** They implement the sst-jucegui `Continuous` or `Discrete` data interface and fire C2S messages when values change.

### Attachment Types

#### PayloadDataAttachment (Continuous — float)

```cpp
template <typename Payload, typename ValueType = float>
struct PayloadDataAttachment : sst::jucegui::data::Continuous
{
  ValueType &value;                       // Reference to actual value in payload
  datamodel::pmd description;            // Parameter metadata
  std::function<void(const PayloadDataAttachment &)> onGuiValueChanged;

  float getValue() const override { return (float)value; }
  void setValueFromGUI(const float &f) override;
  void setValueFromModel(const float &f) override;
  std::string getValueAsStringFor(float f) const override;
  // + quantization, temposync, string conversion
};
```

#### DiscretePayloadDataAttachment (int/enum)

```cpp
template <typename Payload, typename ValueType = int32_t>
struct DiscretePayloadDataAttachment : sst::jucegui::data::Discrete
{
  ValueType &value;
  std::function<void(const onGui_t &)> onGuiValueChanged;
  int getValue() const override { return (int)value; }
  void setValueFromGUI(const int &f) override;
};
```

#### BooleanPayloadDataAttachment

Specialization of DiscretePayloadDataAttachment with optional `isInverted` flag (GUI inversion without affecting engine).

### Creating Attachments: SingleValueFactory

```cpp
template <typename A, typename Msg, typename ABase = A>
struct SingleValueFactory
{
  // Create attachment + widget + add to component in one call:
  template <typename W, typename... Args>
  static void attachAndAdd(
    const typename A::payload_t &p,   // Payload container
    typename A::value_t &val,         // Field to control (reference into p)
    app::HasEditor *e,                // Component with editor ref
    std::unique_ptr<A> &aRes,         // Out: attachment
    std::unique_ptr<W> &wRes,         // Out: widget
    Args... msgArgs                   // Extra args forwarded to C2S message ctor
  );

  // Create attachment + labeled wrapper:
  template <typename W, typename... Args>
  static void attachLabelAndAdd(...);

  // Create attachment only (no widget):
  template <typename... Args>
  static std::unique_ptr<A> attachOnly(...);
};
```

**Usage example (from AdsrPane.cpp):**
```cpp
using attachment_t = connectors::PayloadDataAttachment<engine::AdsrStorage>;
using fac = connectors::SingleValueFactory<attachment_t, cmsg::UpdateZoneOrGroupEGFloatValue>;

fac::attachAndAdd(adsrStorage, adsrStorage.a, this, attachments.A, sliders.A, forZone, idx);
//                ^payload      ^field          ^editor              ^attn       ^widget  ^msg args
```

### How Offsets Work

The factory calculates the byte offset of `val` within `p`:
```cpp
ptrdiff_t pdiff = (uint8_t *)&att.value - (uint8_t *)&p;
```
This `pdiff` is sent in the C2S message so the engine knows which field changed.

### Subscription System

`SingleValueFactory::attachAndAdd()` automatically registers a subscription:
```cpp
// In SCXTEditorDataCache.h:
void addSubscription(void *el, sst::jucegui::data::Continuous *);
void fireAllNotificationsFor(T &obj);  // Fires all subscriptions for this object's address
```

When the S2C handler calls `fireAllNotificationsFor(editorDataCache.adsrStorage)`, all widgets subscribed to any field in that struct get `setValueFromModel()` called.

---

## 5. Widget Catalog (sst-jucegui)

Located in `libs/sst/sst-jucegui/include/sst/jucegui/components/`

### Data Interfaces

```cpp
// data/Continuous.h
struct Continuous {
  virtual float getValue() const = 0;
  virtual void setValueFromGUI(const float &f) = 0;
  virtual void setValueFromModel(const float &f) = 0;
  virtual float getDefaultValue() const = 0;
  virtual float getMin() const = 0;
  virtual float getMax() const = 0;
  virtual std::string getValueAsStringFor(float f) const;
  virtual bool isBipolar() const;
};

// data/Discrete.h
struct Discrete {
  virtual int getValue() const = 0;
  virtual void setValueFromGUI(const int &f) = 0;
  virtual void setValueFromModel(const int &f) = 0;
  virtual int getMin() const = 0;
  virtual int getMax() const = 0;
  virtual std::string getValueAsStringFor(int i) const;
};
```

### Continuous Editors

| Widget | JSON type | Notes |
|--------|-----------|-------|
| `Knob` | `"knob"` | Rotary control; direction VERTICAL or HORIZONTAL |
| `HSlider` | `"hslider"` | Horizontal drag |
| `VSlider` | `"vslider"` | Vertical drag |
| `HSliderFilled` | — | HSlider with fill from baseline |
| `DraggableTextEditableValue` | `"value-edit"` | Text entry + drag |

### Discrete Editors

| Widget | JSON type | Notes |
|--------|-----------|-------|
| `MultiSwitch` | `"multiswitch"` | Enum selector; HORIZONTAL or VERTICAL |
| `ToggleButton` | `"toggle"` | Boolean; DrawMode: CIRCLE, LABELED, TEXT |
| `JogUpDownButton` | `"jog-updown"` | Inc/dec spinner |

### Non-Interactive

`Label`, `RuledLabel`, `MenuButton`, `TextPushButton`

### Widget Lifecycle

```cpp
auto knob = std::make_unique<jcmp::Knob>();    // 1. Create
knob->setSource(attachment.get());              // 2. Bind data source
setupWidgetForValueTooltip(knob, attachment);   // 3. Wire tooltip (continuous only)
knob->setBounds(x, y, w, h);                   // 4. Layout
addAndMakeVisible(*knob);                       // 5. Show
```

### Modulation Display

`ContinuousParamEditor` (base of Knob/HSlider) supports modulation:
```cpp
virtual float getModulationValuePM1() const;
virtual void setModulationValuePM1(const float &f);
virtual bool isModulationBipolar() const;
```
Knobs and sliders visually indicate mod depth via colored arcs/areas.

---

## 6. JSON Layouts

JSON layouts in `src/scxt-plugin/json-assets/` provide data-driven positioning, primarily for processor FX panels.

### Shared classes (`shared-layouts/shared-classes.json`)

```json
{
  "classes": {
    "knob80": { "control-type": "knob", "w": 80, "h": 80, "label-position": "bottom-center" },
    "hslider": { "control-type": "hslider", "w": 80, "h": 15 }
  }
}
```

### Processor layout (`partfx-layouts/delay.json`)

```json
{
  "controls": [
    {
      "name": "delayTime",
      "binding": {"type": "float", "index": 0},
      "class": "knob70",
      "x": 10, "y": 30
    }
  ]
}
```

### JSON Layout Host (`connectors/JsonLayoutEngineSupport.h`)

```cpp
struct JsonLayoutHost : sst::jucegui::layouts::JsonLayoutEngine
{
  virtual std::string resolveJsonPath(const std::string &path) const = 0;
  virtual void createBindAndPosition(
    const json_document::Control &ctrl,
    const json_document::Class &cls) = 0;
};
```

### Control Attributes

| Attribute | Values | Purpose |
|-----------|--------|---------|
| `control-type` | `"knob"`, `"hslider"`, `"vslider"`, `"value-edit"`, `"multiswitch"`, `"toggle"` | Widget type |
| `binding` | `{"type": "float"\|"int", "index": N}` | Which processor parameter |
| `class` | string | Reference to shared class for size/style |
| `x`, `y`, `w`, `h` | int | Position and size |
| `visibleIf` | condition | Conditionally show control |
| `enabledIf` | condition | Conditionally enable control |
| `label` | string | Display label text |
| `force-quantized` | bool | Always quantize movements |

---

## 7. HasEditor Mixin

Components needing engine access inherit from `HasEditor`:
```cpp
// app/HasEditor.h
struct HasEditor {
  SCXTEditor *editor;
  HasEditor(SCXTEditor *e) : editor(e) {}

  template <typename M>
  void sendToSerialization(const M &m) { /* sends C2S message */ }

  void updateValueTooltip(const sst::jucegui::data::Continuous &);
  void setupWidgetForValueTooltip(Widget *, Attachment *);
};
```

---

## 8. S2C Response Handlers

All S2C message handlers are methods on `SCXTEditor`, implemented in:
`src/scxt-plugin/app/editor-impl/SCXTEditorResponseHandlers.cpp`

Pattern:
```cpp
void SCXTEditor::onGroupOrZoneEnvelopeUpdated(
    const scxt::messaging::client::adsrViewResponsePayload_t &payload)
{
    const auto &[forZone, which, active, env] = payload;
    if (forZone)
    {
        editScreen->getZoneElements()->eg[which]->adsrChangedFromModel(env);
    }
}
```

The handler both updates `editorDataCache` and propagates to the relevant panel.

---

## 9. Selection System

```cpp
// In SCXTEditor:
std::optional<selection::SelectionManager::ZoneAddress> currentLeadZoneSelection;
selection::SelectionManager::selectedZones_t allZoneSelections;  // multi-select
std::set<int> groupsWithSelectedZones;

bool isSelected(const selection::SelectionManager::ZoneAddress &a);
bool isAnyZoneFromGroupSelected(int groupIdx);
```

Panels check selection to decide what data to show and what messages to send.

---

## 10. Complete Workflow: Adding a New Parameter to the UI

### Step 1: Engine field (already covered in shortcircuit-engine skill)

Add field to the relevant data struct, e.g. `engine::Zone::ZoneOutputInfo::myNewParam`.

### Step 2: Streaming (already covered in shortcircuit-streaming skill)

Add to JSON traits and ensure SC_DESCRIBE has metadata for the field.

### Step 3: Add C2S message

In `src/scxt-core/messaging/client/group_or_zone_messages.h` (or appropriate file):
```cpp
CLIENT_TO_SERIAL_CONSTRAINED(
    UpdateZoneOrGroupMyNewParam,
    c2s_update_zone_or_group_my_new_param,
    detail::indexedZoneOrGroupDiffMsg_t<float>,
    engine::Zone::ZoneOutputInfo,
    detail::updateZoneOrGroupIndexedMemberValue(
        &engine::Zone::outputInfo,
        &engine::Group::groupOutputInfo,
        payload, engine, cont));
```

Add the enum to `ClientToSerializationMessagesIds` in `client_serial.h` and the specialization in `client_serial_impl.h`.

### Step 4: Wire S2C response handler

In `SCXTEditorResponseHandlers.cpp`:
```cpp
void SCXTEditor::onZoneOutputInfoUpdated(...)
{
    auto [active, inf] = p;
    editorDataCache.zoneOutputInfo = inf;
    editorDataCache.fireAllNotificationsFor(editorDataCache.zoneOutputInfo);
    editScreen->getZoneElements()->routingPane->repaint();
}
```

Register the dispatch in the message switch in the same file.

### Step 5: Create attachment and widget in the panel

```cpp
// In RoutingPane.cpp (or wherever appropriate):
using attachment_t = connectors::PayloadDataAttachment<engine::Zone::ZoneOutputInfo>;
std::unique_ptr<attachment_t> myNewParamAttachment;
std::unique_ptr<jcmp::Knob> myNewParamKnob;

using fac = connectors::SingleValueFactory<
    attachment_t,
    cmsg::UpdateZoneOrGroupOutputFloatValue>;

fac::attachAndAdd(info, info.myNewParam, this, myNewParamAttachment, myNewParamKnob);
myNewParamKnob->setBounds(x, y, 80, 80);
addAndMakeVisible(*myNewParamKnob);
```

The `SingleValueFactory` automatically registers the subscription — no extra steps needed.

---

## 11. Common Mistakes

| Mistake | Fix |
|---------|-----|
| Widget not visible | Forgot `addAndMakeVisible(*widget)` |
| Widget not updating on S2C | `addSubscription` not called — use `SingleValueFactory`, it handles this |
| Wrong offset sent to engine | Ensure `val` is a reference into the same object as `p` |
| Attachment destroyed early | Keep attachment alive as long as widget is alive (usually `unique_ptr` member) |
| JSON layout file not found | Check `json-assets/` path and `resolveJsonPath()` implementation |
| No tooltip | Call `setupWidgetForValueTooltip(widget.get(), attachment.get())` |

---

## 12. Important Files Reference

| File | Purpose |
|------|---------|
| `src/scxt-plugin/app/SCXTEditor.h` | Root editor component |
| `src/scxt-plugin/app/editor-impl/SCXTEditorResponseHandlers.cpp` | All S2C handlers |
| `src/scxt-plugin/app/SCXTEditorDataCache.h` | Local state cache + subscriptions |
| `src/scxt-plugin/app/HasEditor.h` | Editor-aware component mixin |
| `src/scxt-plugin/connectors/PayloadDataAttachment.h` | Attachment classes + factories |
| `src/scxt-plugin/connectors/JsonLayoutEngineSupport.h` | JSON layout widget creation |
| `src/scxt-plugin/app/edit-screen/EditScreen.h` | Main panel hierarchy |
| `src/scxt-plugin/app/edit-screen/components/AdsrPane.h` | Example: ADSR panel |
| `src/scxt-plugin/app/edit-screen/components/RoutingPane.cpp` | Example: routing + output |
| `src/scxt-plugin/json-assets/` | JSON layout files for processors |
| `libs/sst/sst-jucegui/include/sst/jucegui/data/Continuous.h` | Widget data interface |
| `libs/sst/sst-jucegui/include/sst/jucegui/components/` | All widget types |
