# Rules packs

A rules pack is a folder of four markdown files the engine reads as its source of truth. Packs are how Cleartext stays open without forcing anyone to publish their standards.

## The four files

| File | Required | Defines |
|------|----------|---------|
| `voice.md` | Yes | Identity, audience, register, personal forbidden phrases |
| `phrases.md` | Yes | Forbidden phrases and rewrites |
| `playbooks.md` | Yes | Structural standards per channel |
| `gates.md` | Yes | Quality gates including AI-pattern detection |

A `README.md` is optional but recommended.

## How the engine resolves standards

1. The loaded pack is the source of truth.
2. Where the pack is silent, the engine baseline fills in.
3. Where the pack and baseline conflict, **the pack wins** — it's more specific.
4. `voice.md`'s personal forbidden phrases stack on top of `phrases.md`.

## Loading a pack

**Claude Projects:** upload the four files to the project.
**ChatGPT / LLMs:** paste them into context or append to the system prompt.
**Pipelines:** concatenate them with the system prompt. See [`integrations.md`](integrations.md).

The engine only reads one pack at a time. To switch packs, swap the four files.

## Building your own

1. Copy `packs/_template/` to `packs/your-name/`.
2. Run `setup` in the engine to generate `voice.md`, or fill it in by hand.
3. Extend `phrases.md`, `playbooks.md`, and `gates.md` beyond the starter floor.
4. Keep it private — the root `.gitignore` excludes everything under `packs/` except `starter` and `_template`.

## What separates a starter pack from a mature one

The starter pack is a floor. A mature pack carries depth the starter deliberately omits:

- **phrases.md** — niche jargon, competitor language, dead phrases specific to your space, rewrite logic in your actual voice
- **playbooks.md** — variant structures, opening/closing pattern libraries, register shifts by audience, calibration notes
- **gates.md** — a deeper AI-pattern list kept current with model drift, format gates tuned to your standards, domain-specific checks
- **voice.md** — real voice samples, sharp audience detail, the specifics that make output sound like one person

This depth is the difference between "good generic output" and output that's unmistakably yours. It's also why the framework is open but the best packs stay private.

## Sharing packs (optional)

If you want to publish a pack — for a public brand, a team standard, or a community resource — drop it in `packs/` and submit a PR. Only share packs you're comfortable making public. See [`../CONTRIBUTING.md`](../CONTRIBUTING.md).
