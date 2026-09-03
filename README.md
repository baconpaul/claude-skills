# Surge Synth Team — Claude Code skills

Reference and procedure skills for the Surge Synth Team codebases: ShortCircuit XT,
the `sst-*` libraries, and the clap-first SideQuest plugins.

These are working documents for Claude Code. They exist because these codebases have
conventions that are expensive to rediscover from the source every session — the
three-thread messaging contract in ShortCircuit, the attachment/offset trick in its UI,
the responder contract in the voice manager. A skill earns its place by holding the
things you cannot get from reading one file.

## Install

Skills live in `~/.claude/skills`. Either clone directly:

```bash
git clone git@github.com:baconpaul/claude-skills ~/.claude/skills
```

or, if you already keep skills there, clone elsewhere and symlink the ones you want:

```bash
git clone git@github.com:baconpaul/claude-skills ~/src/claude-skills
ln -s ~/src/claude-skills/shortcircuit-engine ~/.claude/skills/shortcircuit-engine
```

Claude picks them up on the next session. Nothing else to configure.

## What is here

| Skill | Scope |
|---|---|
| `shortcircuit-engine` | ShortCircuit XT engine, DSP, voices, samples, undo (`src/scxt-core/`) |
| `shortcircuit-streaming` | ShortCircuit XT serialization and messaging (`json/`, `messaging/`) |
| `shortcircuit-ui` | ShortCircuit XT UI and attachments (`src/scxt-plugin/`) |
| `sc-stream-enum` | Procedure: make a ShortCircuit enum JSON-streamable |
| `sst-voicemanager` | The `sst-voicemanager` library |
| `sst-filters` | Procedure: add a filter to `sst-filters` |
| `sst-param-metadata` | `ParamMetaData` in `sst-basic-blocks` |
| `spectrumworx-engine` | SpectrumWorx engine and plugin layer (threading, parameters, streaming) |
| `spectrumworx-dsp` | SpectrumWorx spectral effects and the effect contract |
| `spectrumworx-ui` | SpectrumWorx interface (`src/gui/`) |
| `six-sines-dsp` | Six Sines synth engine (`src/dsp/`, `src/synth/`) |
| `six-sines-ui` | Six Sines UI (`src/ui/`) |
| `golden-source` | Procedure: add golden-value regression tests to a C++ project |
| `sidequest-setup` | Procedure: clone a new SideQuest plugin shell |
| `patch-to-main` | The SideQuest `patch`/`patchMain` architecture, and how to migrate to it |

The three SpectrumWorx skills are deliberately thin: that repo maintains its own
`doc/tech/` — ten current, dated, evidence-carrying documents — and the skills route to it
rather than restating it. Read the document a skill points you at.

The three SideQuest-related skills work together: `patch-to-main` is the specification for
the engine-owned `patch`/`patchMain` model, `sidequest-setup` only ever generates shells
that satisfy it, and `six-sines-dsp` §9 documents the richest live implementation.

## Conventions these skills follow

They are written to stay true as the code moves, and to work on anyone's machine.

**No absolute paths.** A skill names its repo by GitHub slug. Every path inside it is
relative to that repo's root.

**`$B` is your build directory.** These repos are built with CMake, and everyone picks a
different directory name — `build`, `cmake-build-debug` (CLion), `ignore/build`. Skills
write commands as `cmake --build $B --target foo`. Set it once per shell:

```bash
B=cmake-build-debug     # or wherever you configured
```

**No point-in-time facts.** No test counts, no "verified on <date>", no streaming version
numbers, no "this is the next thing I plan to work on". These are wrong within weeks and
a reader cannot tell a stale one from a live one. Where a count or a list genuinely helps,
the skill gives the command that regenerates it instead.

**No mirroring of what a grep answers better.** Constant tables, file listings and widget
catalogs drift the moment someone adds a line. Skills point at the file and explain only
the entries whose meaning is not obvious from the name.

**What does belong**: architecture and threading contracts, invariants, the reason a
pattern exists, step-by-step procedures for the multi-file changes that are easy to get
half-right, and the sharp edges that have actually cost someone a day.

## Keeping them honest

The failure mode is silent: a skill keeps sounding authoritative long after the code
moved, and sends you to write something that will not compile. When you change something
a skill describes, update the skill in the same change.

To re-audit a skill against the code, ask Claude to verify its factual claims — API
names, file lists, macro signatures — against the current source, and report what no
longer holds. That pass is cheap and worth running whenever a skill has not been touched
in a few months.

## Contributing

PRs welcome, particularly corrections. If you find a skill that misled you, say so in the
issue — a wrong skill is worse than a missing one.
