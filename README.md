<div align="center">

# Cleartext

**A voice-disciplined writing engine for B2B enterprise technology content.**

Lead with the argument. Kill the fluff. Don't sound like a machine.

[Quick start](#quick-start) · [How it works](#how-it-works) · [Modes](#modes) · [Rules packs](#rules-packs) · [Examples](examples/) · [Contributing](CONTRIBUTING.md)

</div>

---

Cleartext is a prompt framework, not an app. It turns any capable LLM into a production writing environment with enforced voice standards — the kind of standards most "brand voice" tooling describes but never actually applies once generation starts.

No install. No dependencies. Plain markdown that runs anywhere a system prompt does: Claude Projects, ChatGPT, a local model, or your own pipeline.

## Why it exists

Two problems killed every house-style guide ever written:

1. **Nobody enforces it.** The style guide lives in a wiki. The model generates whatever it wants. The gap never closes.
2. **AI prose has a tell.** Even clean, on-brand output increasingly reads as machine-generated — and readers notice.

Cleartext closes both gaps at the point of generation. Standards are enforced as gates the output must pass, not suggestions it might follow. And a dedicated detection layer strips the patterns that mark text as machine-written.

## How it works

Cleartext is **open-core**. The engine is fully open. The depth is pluggable.

```
┌─────────────────────────────────────────────┐
│  ENGINE (open)                              │
│  system prompt · mode router · gate runner  │
└──────────────────┬──────────────────────────┘
                   │ loads
        ┌──────────┴──────────┐
        │  RULES PACKS         │
        │                      │
        │  starter  (open)     │  ← ships with the repo, usable today
        │  your-pack (private) │  ← your real standards, never committed
        └──────────────────────┘
```

A **rules pack** is a folder of four files the engine reads at runtime:

| File | Defines |
|------|---------|
| `voice.md` | The voice profile — identity, audience, register |
| `phrases.md` | Forbidden phrases and their rewrites |
| `playbooks.md` | Structural standards per channel |
| `gates.md` | Quality gates, including AI-pattern detection |

The repo ships a complete, working **starter pack**. It's deliberately a floor, not a ceiling — enough to produce good output immediately, structured so you can extend it into something that's genuinely yours. Build your own pack in `packs/your-name/`, keep it private (the `.gitignore` is already set up for it), and the engine loads it exactly the same way.

This is the point: **you can share the framework without sharing your edge.**

## Quick start

### Claude Projects
1. New Project → paste [`prompts/system-prompt.md`](prompts/system-prompt.md) into instructions.
2. Upload the four files from [`packs/starter/`](packs/starter/).
3. Type `setup` to calibrate your voice, or edit `voice.md` directly.

### ChatGPT / any LLM
1. Paste `prompts/system-prompt.md` as the system message.
2. Append the four starter-pack files, or load them as context.
3. Calibrate and go.

### Your own pipeline
Concatenate `system-prompt.md` + the four pack files into one system prompt. See [`docs/integrations.md`](docs/integrations.md) for CI, scripting, and API patterns.

## Modes

Cleartext runs eight modes. Five core, three advanced.

| Mode | Does |
|------|------|
| **Generate** | Raw notes or a topic → finished content |
| **Edit** | A draft → rewritten in your voice + change log |
| **Repurpose** | Finished content → rebuilt for a new channel |
| **Audit** | A draft → 1–10 voice score with line-level failures |
| **Angle** | Messy notes → the single sharpest argument |
| **Headline lab** | A piece → ranked headline/subject options |
| **Hook tester** | An opener → diagnosis + stronger alternatives |
| **Series planner** | A theme → a sequenced multi-piece content arc |

Full mode reference: [`modes/`](modes/).

## Rules packs

- [`packs/starter/`](packs/starter/) — the open default. Works today.
- [`packs/_template/`](packs/_template/) — empty scaffold for building your own.
- Your private pack — `packs/your-name/`, gitignored, never shared.

See [`docs/rules-packs.md`](docs/rules-packs.md) for the pack spec.

## Examples

Real input → output pairs for every mode, plus annotated before/after edits, live in [`examples/`](examples/).

## Contributing

New channels, new modes, and community rules packs are all welcome — without touching anyone's private standards. See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, ship it commercially.
