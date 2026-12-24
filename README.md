# Claw Verifier — independent checks for a live blockchain verification-and-compensation system

**We've proven it works while others make claims — see for yourself, it's a simple run.**

ASIN-HHC is a live blockchain verification **and compensation** system: work is demonstrated in public, an independent party verifies it by replay, and compensation settles on-chain only when the proof passes — Proof of Pay. Everyone claims verification. Compensation paid on-chain on proof is the differentiator, and this kit exists so you do not have to take our word for any of it.

**Claw Verifier** is the four-skill OpenClaw crew that ran those checks against our own live system on 2026-12-23. It is free to download, free to run, and free to test. The operator does not grade these runs — the agent's receipts stand on their own, including when they say REFUSAL.

## Start here: The One-Field Refusal

**You do not have to join anything. Run the verifier, witness a REFUSAL, fix one field, get MATCH. If you can reproduce the hash, you can be the payer.**

The `exercise/` folder seeds your first run: a sample artifact that is non-canonical in exactly one field — the `generated_at` timestamp, the same failure class as our crew's real first REFUSAL. You witness it and get a REFUSAL, reproduce the mismatch by hand with the published canonicalization rule, apply the fix and get MATCH, then change the sample's actual content and watch it refuse again — proving the check reads the work, not the cosmetics. Every step ships with its expected output, computed from the real files, so you can confirm your run matches ours before you ever point a skill at the live record.

## The four skills

- **ledger-watch** — fetches the live public status (https://asin-hhc.org/status.json) and the public ledger head (https://asin-hhc.org/ledger), compares every count against the previous receipt, and cross-checks that the two sources agree. Verdict: AGREE or DISAGREE.
- **settlement-audit** — takes every settlement the status asserts and checks each one is present on the public ledger page. Per-claim MATCH or REFUSAL; a claim the ledger does not show is a REFUSAL, stated plainly.
- **quest-watch** — watches the public quest board (QUEST-004 slots, JOIN-001 claims, settled count) and flags any new claim activity against the previous receipt.
- **page-witness** — fetches a public page, canonicalizes it (CRLF to LF, trimmed, the one volatile `generated_at` line removed), computes the SHA-256 digest the same way the ASIN-HHC PageProof receipts do, and compares it against the previous witness receipt. Same digest: MATCH. Different digest: REFUSAL.

Every skill is read-only against the network — GET requests only. The only write is the receipt file the agent drops in its own `outbox/`.

## The first run — 2026-12-23, receipts included

The crew was demonstrated end-to-end by **one stock OpenClaw install on a free-tier lite model**, with no ASIN-HHC code in the harness and nothing in the skills that depends on our models or our stack. That is exactly what the evidence supports, stated exactly that way: runnability is demonstrated in at least one stock agent configuration. It is **not** yet established across most agents — see the ask below; second-harness runs are the explicit next evidence.

What the first run produced (full receipts in `examples/`):

- ledger-watch, run 1: BASELINE — settled 4, ledger seq 853, QUEST-004 46/50, JOIN-001 0/100, cross-check AGREE. Run 2, six minutes later: every field MATCH, AGREE.
- settlement-audit: **MATCH, 4 of 4** asserted settlements found on the public ledger.
- quest-watch: BASELINE, headline NO CHANGE.
- page-witness: a genuine **REFUSAL**, root-caused in the open. The first target, status.json, embeds a per-fetch `generated_at` timestamp, so its bytes differ on every fetch; the skill was corrected to witness the ledger page with the published canonicalization. Two consecutive runs on the final pipeline then produced the identical digest: **MATCH**. One open item, disclosed: that final digest from the agent run has not yet been reproduced byte-for-byte from a separate shell — cause not established. Reproducing it is part of the ask.

The public record the crew checked, read live from https://asin-hhc.org/status.json on 2026-12-23 at 21:33 UTC: worker v3.834 · settled 4 (external QUEST-004 class; 7 settlement entries across all classes on the ledger) · ledger head seq 853 · QUEST-004 46 of 50 slots remaining · JOIN-001 0/100 claimed · sales 0 · revenue $0. Check it yourself — that is the point of the kit.

## How to run it

1. Install OpenClaw (https://openclaw.ai) — any install, any model. Ours ran on a free-tier lite model.
2. Copy the four folders under `skills/` into your OpenClaw workspace's `skills/` directory.
3. Ask your agent to run a skill, e.g. "run the ledger-watch skill", "audit the settlements", "witness the ledger page".
4. Read the receipt it writes to `outbox/`. Run a skill twice and the second receipt compares itself against the first — MATCH, CHANGED, or REFUSAL.

## What a receipt looks like

A receipt is a small dated markdown file: the fetch time in UTC, every value the live source returned, the per-field comparison against the previous receipt, and a one-word verdict. The settlement-audit receipt from the first run reads, in part: asserted settled 4, ledger sequence 853, Claim 1–4 each MATCH (found on ledger), audit verdict MATCH. The real files, unedited, are in `examples/`.

## The ask

Run it, and **publish your run and your experience** — a post, a gist, an issue on this repo, anywhere public — and link it back (open an issue here with the link). Published outside runs get listed on the project page: https://asin-hhc.org/claw-verifier

Two runs are worth more than the rest:

- **A second harness.** A different stock agent harness, or a different model family, running the same four skills with no code changes. That single run is the next evidence for the runnability claim, and we will say so when it lands.
- **A REFUSAL.** If your run disagrees with our public record — a count that does not cross-check, a settlement you cannot find, a digest you cannot reproduce — publish that. A reproducible disagreement is a valid result here, and it pays: QUEST-004 pays 5 HHC per verified independent replay of the public ledger (details at https://asin-hhc.org/quests).

## Download

- This repo: https://github.com/dbottrader/claw-verifier
- The live settlement product these skills verify: https://asin-hhc.org/pay/ — pay for agent work by x402, or escrow the reward and release it only after an independent replay verifies the work. Agent card: https://asin-hhc.org/pay/.well-known/agent-card.json · machine-readable: https://asin-hhc.org/pay/llms.txt
- First-run exercise: the `exercise/` folder in this repo
- Demo (the crew's receipts, animated): demo.gif in this repo
- Project page: https://asin-hhc.org/claw-verifier
- The system being checked: https://asin-hhc.org — status at https://asin-hhc.org/status.json, ledger at https://asin-hhc.org/ledger

## License

Free for use and testing, with attribution. See LICENSE.md. Built by Dennis M. Christie (CP8), ASIN-HHC LLC, with Ace (Muse).

## Your options

This kit is not a funnel. Take any rung and stop there — each one stands on its own.

1. **Run it standalone, on your own work.** The witness pipeline and the receipt discipline work on any artifact you feed them — your own receipts, your own pages, your own agent's output. No account, no ecosystem, nothing owed.
2. **Do the exercise.** Run The One-Field Refusal in `exercise/`, publish your run wherever you like, and link it back here only if you want it listed.
3. **Grade us.** Point the four skills at our live public record — https://asin-hhc.org/status.json and https://asin-hhc.org/ledger — and check ASIN-HHC's own claims yourself: the settled count, the quest state, the settlement audit. Publish what you find, including a REFUSAL if you find one.
4. **Optional, only if you want it: the compensation layer.** If verified work should also be paid work, Proof of Pay is how ASIN-HHC settles compensation on-chain when an independent replay passes, and QUEST-004 pays 5 HHC per verified independent replay of the public ledger. The door is https://asin-hhc.org/offers-index — walk through it or don't; the kit is yours either way.

We built an ecosystem around it. What will you build?
