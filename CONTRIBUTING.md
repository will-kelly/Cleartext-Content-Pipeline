# Contributing to Cleartext

Cleartext is built to be extended without forcing anyone to expose their private standards. There are three clean ways to contribute.

## 1. Add a channel or mode

The engine and playbooks cover common B2B channels and eight modes. If a channel or mode is missing:

- **New channel:** add its structural standard to `packs/starter/playbooks.md` and a checklist to `packs/starter/gates.md`. Keep it at starter depth — a floor others can build on.
- **New mode:** add a reference file in `modes/`, register it in the engine prompt's mode list, and give it an output contract. Modes should be general-purpose, not tuned to one person's workflow.

## 2. Share a rules pack

If you maintain a pack you're comfortable making public — a brand standard, a team style, a niche template — submit it under `packs/your-pack-name/`.

Rules:
- Four files: `voice.md`, `phrases.md`, `playbooks.md`, `gates.md`, plus a `README.md`.
- Only submit packs you have the right to publish. **Never submit a pack containing a client's, employer's, or anyone else's confidential standards.**
- Public packs should be genuinely reusable, not a thin wrapper around the starter.

## 3. Improve the engine or docs

Bug fixes, clearer instructions, better examples, tighter output contracts. The engine prompt is the most sensitive surface — changes there affect everyone, so explain the reasoning in your PR.

---

## What not to contribute

- **Anyone's private edge.** If a phrase list, gate set, or playbook is what makes someone's output distinctive and they didn't choose to publish it, it doesn't belong in a PR.
- **Packs that are mostly the starter pack with a new name.**
- **Modes or channels so specific they only serve one workflow.** Keep contributions general; keep the specific stuff in your private pack.

## Style

Cleartext's own docs follow Cleartext's rules: lead with the point, no filler, sentence-case headings, no buzzwords. Eat the dog food.

## PR checklist

- [ ] Change is general-purpose, not a private standard
- [ ] New packs contain only publishable content
- [ ] New modes/channels include an output contract or checklist
- [ ] Docs updated if behavior changed
- [ ] No confidential client/employer material anywhere in the diff
