---
name: six-sines-ui
description: Reference for the Six Sines synthesizer UI (src/ui/). Covers panel hierarchy, data binding patterns, widget types, modulation display, editor layout, and message passing. Use before making UI changes.
user-invocable: true
trigger: |
  Use when the user wants to modify the UI, add controls, change layout, add panels, wire new
  parameters to widgets, or work on any code in src/ui/.
---

# Six Sines UI Reference

**Project root:** `/Users/paul/dev/music/sidequests/six-sines`
**UI framework:** JUCE + sst-jucegui
**Editor size:** 688×812 px fixed

---

## Panel Hierarchy

```
SixSinesEditor (jcmp::WindowPanel, 688×812)
├── PresetButton (JogUpDownButton)
├── VUMeter
├── SourcePanel (jcmp::NamedPanel)        — 6 operators: ratio knobs, power toggles
├── MatrixPanel (jcmp::NamedPanel)        — 6×6 routing matrix (diagonal=self, upper=op→op)
├── MainPanel (jcmp::NamedPanel)          — output level, pan, fine-tune, playmode button
├── MixerPanel (jcmp::NamedPanel)         — per-operator level, pan, solo
├── MacroPanel (jcmp::NamedPanel)         — 6 macro controls
└── SinglePanel (jcmp::NamedPanel)        — modal edit panel (hamburger menu navigation)
    ├── MainSubPanel
    ├── MainPanSubPanel
    ├── FineTuneSubPanel
    ├── PlayModeSubPanel
    ├── MatrixSubPanel
    ├── SelfSubPanel
    └── SourceSubPanel
```

**Layout (resized()):**
```
┌─────────────────────────────────────┐
│ [PresetButton]      [VUMeter]       │  33px
├──────────────────┬──────────────────┤
│ SourcePanel      │ MainPanel        │  ~79px
├──────────────────┼──────────────────┤
│ MatrixPanel      │ MixerPanel       │  ~350px
│                  │ MacroPanel       │
├──────────────────┴──────────────────┤
│ SinglePanel (modal sub-panels)      │  220px
└─────────────────────────────────────┘
```
`flipSourceAndMatrix` flag (default on) inverts vertical order of Source/Matrix.

---

## File Map

```
src/ui/
├── six-sines-editor.h/cpp     — Root editor: queue management, idle timer, panel lifecycle
├── source-panel.h/cpp         — SourcePanel + SourceSubPanel
├── matrix-panel.h/cpp         — MatrixPanel + MatrixSubPanel
├── main-panel.h/cpp           — MainPanel + MainSubPanel
├── mainpan-sub-panel.h/cpp    — MainPanSubPanel
├── finetune-sub-panel.h/cpp   — FineTuneSubPanel
├── playmode-sub-panel.h/cpp   — PlayModeSubPanel
├── self-sub-panel.h/cpp       — SelfSubPanel (self-feedback node editing)
├── mixer-panel.h/cpp          — MixerPanel
├── macro-panel.h/cpp          — MacroPanel
├── patch-data-bindings.h      — PatchContinuous, PatchDiscrete, data binding helpers
├── lffo-components.h          — LFOComponents<Comp, Patch> mixin
├── dahdsr-components.h        — DAHDSRComponents<Comp, PatchPart> mixin
├── modulation-components.h    — ModulationComponents<Comp, Patch> mixin
├── clipboard.h/cpp            — Clipboard (copy/paste for env/LFO/mod sets)
├── knob-highlight.h/cpp       — KnobHighlight overlay
├── preset-data-bindings.h/cpp — PresetDataBinding (factory + user presets)
├── vu-meter.h/cpp             — VUMeter
└── component-helpers.h        — createComponent, createRescaledComponent, layout helpers
```

---

## Data Binding

### `PatchContinuous` (float parameters)
Inherits `jdat::Continuous`. Reads/writes `editor.patchCopy.param.value`.

### `PatchDiscrete` (int/enum parameters)
Inherits `jdat::Discrete`. Same access pattern.

### Wiring a parameter to a widget
Use `createComponent`:
```cpp
template <typename P, typename T, typename Q, typename... Args>
void createComponent(SixSinesEditor &e, P &panel, const Param &parm,
                     std::unique_ptr<T> &cm, std::unique_ptr<Q> &pc, Args... args)
```
- `T` = widget type (Knob, VSlider, MenuButton, ToggleButton, …)
- `Q` = PatchContinuous or PatchDiscrete
- Automatically wires: onBeginEdit, onEndEdit, onIdleHover, tooltip, CLAP param ID

For non-linear mapping (log curves, throw zones):
```cpp
createRescaledComponent(editor, panel, param, componentPtr, rescalerPtr)
// rescalerPtr = CubicThrowRescaler<PatchContinuous>
```

### Parameter update flow
```
User drags knob
  → onBeginEdit → editor sends BEGIN_EDIT to audio thread
  → setValueFromGUI() → updates patchCopy + queues SET_PARAM message
  → requestParamsFlush() → notifies CLAP host
  → onEndEdit → sends END_EDIT
```

Audio → UI updates via `audioToUIQueue` in `SixSinesEditor::idle()` (runs at ~60fps):
```cpp
if (aum->action == UPDATE_PARAM)  setAndSendParamValue(id, value, false);
if (aum->action == UPDATE_VU)     vuMeter->setLevels(v1, v2);
```

---

## Widget Types

| Widget | Use |
|--------|-----|
| `jcmp::Knob` | Continuous rotary (ratio, level, pan, depth) |
| `jcmp::VSlider` | Vertical slider (DAHDSR envelope times) |
| `jcmp::HSliderFilled` | Horizontal slider with fill (mod depth, feedback) |
| `jcmp::MenuButton` | Discrete selector (LFO shape, trigger mode, mod source/target) |
| `jcmp::MultiSwitch` | Multi-option toggle (waveform, mode) |
| `jcmp::ToggleButton` | Boolean (active, solo, temposync, bipolar) |
| `jcmp::TextPushButton` | Action button with custom callback |
| `jcmp::JogUpDownButton` | Preset navigation |
| `jcmp::GlyphButton` | Icon button (+/- ratio steps) |
| `jcmp::RuledLabel` | Section header with divider line |
| `jcmp::Label` | Read-only text |
| `jcmp::DraggableTextEditableValue` | Numeric text input |

---

## Mixin Templates

Sub-panels mix in up to three templates. Each provides setup + member variables:

### `DAHDSRComponents<Comp, PatchPart>`
6 VSliders (D/A/H/D/S/R) + 3 shape knobs (attack/decay/release curve).
```cpp
void setupDAHDSR(SixSinesEditor &e, juce::Component *comp,
                 const PatchPart &node, bool hasDelay=true);
void layoutDAHDSR(juce::Rectangle<int> bounds);
```

### `LFOComponents<Comp, Patch>`
Rate knob, deform knob, start-phase knob, shape selector, temposync toggle, bipolar toggle, enveloped toggle.
```cpp
void setupLFO(SixSinesEditor &e, juce::Component *comp, const Patch &node);
void layoutLFO(juce::Rectangle<int> bounds);
```
Temposync: `setTemposyncPowerPartner(discretePtr)` links sync toggle to rate knob format.

### `ModulationComponents<Comp, Patch>`
`numModsPer=3` slots, each: source MenuButton, target MenuButton, HSliderFilled depth.
```cpp
void setupModulation(SixSinesEditor &e, juce::Component *comp, const Patch &node);
void layoutModulation(juce::Rectangle<int> bounds);
void resetSourceLabel(int i);   // re-reads source name from modMatrixConfig
void resetTargetLabel(int i);   // re-reads target name from patchPtr->targetList
```
Width constant: `uicModulationWidth = 150px`.

### Typical sub-panel struct
```cpp
struct SourceSubPanel : juce::Component, HasEditor,
    DAHDSRComponents<SourceSubPanel, Patch::SourceNode>,
    LFOComponents<SourceSubPanel, Patch::SourceNode>,
    ModulationComponents<SourceSubPanel, Patch::SourceNode>
{
    void populate(int opIndex);
    void resized() override;
};
```

---

## Panel Activation (click → edit panel)

1. `MouseDown` on panel → check `rectangleFor(idx)` → call `beginEdit(idx)`
2. Editor: `hideAllSubPanels()` → show correct sub-panel → update SinglePanel title
3. `KnobHighlight` overlay paints semi-transparent rect over selected control
4. Sub-panel's `populate(idx)` re-binds all data bindings to the selected operator/node

---

## Layout Helpers (`component-helpers.h`)

```cpp
positionKnobAndLabel(x, y, knob, label)
positionPowerKnobAndLabel(x, y, power, knob, label)
positionPowerKnobSwitchAndLabel(x, y, power, sw, knob, label)
```

**Accessibility / keyboard traversal:**
```cpp
setTraversalId(component.get(), id);  // sequential int
setClapParamId(component.get(), paramId);
```

**Naming conventions:**
- `D` suffix = data binding (`panD` → `PatchContinuous`)
- `L` suffix = label (`panL`)
- `A` suffix = adapter/rescaler (`lfoDepDA`)
- Arrays follow `knobs[numOps]` + `knobsData[numOps]` parallel pattern

---

## Message Types

**UI → Audio (`MainToAudioMsg::Action`):**
`SET_PARAM`, `BEGIN_EDIT`, `END_EDIT`, `REQUEST_REFRESH`, `EDITOR_ATTACH_DETATCH`, `EDITOR_ZOOM`

**Audio → UI:**
`UPDATE_PARAM`, `UPDATE_VU`, `SET_PATCH_NAME`, `DO_PARAM_RESCAN`

---

## Clipboard (`src/ui/clipboard.h`)

Static storage for copy/paste of parameter groups:
- Envelope set (DAHDSR values)
- LFO set (all LFO params)
- Full node (env + LFO + modulation)

Used via `SupportsClipboard` mixin on sub-panels.

---

## Theme

- Default: SST JUCEGUI dark theme via `LookAndFeelManager`
- Light skin: `defaultsProvider->getUserDefaultValue(Defaults::useLightSkin, false)`
- Components that need theme-aware painting check this flag directly
- `KnobHighlight` and `MatrixPanel::paint()` adjust colors per theme

---

## Common Tasks

**Add a new knob to an existing sub-panel:**
1. Declare `std::unique_ptr<jcmp::Knob> myKnob` and `std::unique_ptr<PatchContinuous> myKnobD` in the struct
2. Call `createComponent(editor, *this, patch.myParam, myKnob, myKnobD)` in `populate()`
3. Position it in `resized()`
4. If parameter needs a label: add `std::unique_ptr<jcmp::Label> myKnobL`, set text in `populate()`

**Add a new discrete control (enum/bool):**
Same as above but use `PatchDiscrete` and `jcmp::MenuButton` or `jcmp::ToggleButton`.

**Add a new sub-panel:**
1. Create `my-sub-panel.h/cpp` following existing patterns
2. Declare `std::unique_ptr<MySubPanel> mySubPanel` in `SixSinesEditor`
3. Construct and `addChildComponent()` in editor constructor
4. Call `mySubPanel->setVisible(true)` in appropriate `beginEdit()` handler
5. Add to `hideAllSubPanels()`