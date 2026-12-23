# The One-Field Refusal — a seeded first run

**You do not have to join anything. Run the verifier, witness a REFUSAL, fix one field, get MATCH. If you can reproduce the hash, you can be the payer.**

This exercise recreates, in five minutes and with files in this folder, the exact failure the Claw Verifier crew hit on its real first run on 2026-12-23. That day, the page-witness skill hashed a live status file twice and got two different digests — a genuine REFUSAL — because the file embeds a `generated_at` timestamp that changes on every fetch. The receipts are in `../examples/`: `page-witness-2026-12-23-1413.md` (BASELINE, digest `da660abf7228…`) and `page-witness-2026-12-23-1415.md` (REFUSAL, `da660abf7228 -> 2df8a33a0b70`). The fix was a published canonicalization rule; two consecutive runs then produced the identical digest `a48ab3d93fb3…` — MATCH (`page-witness-ledger2-2026-12-23-1428.md`).

Here you do the same thing by hand, on a sample small enough to see whole.

## The files

- `sample-artifact-v1.txt` — a small status-like artifact.
- `sample-artifact-v2.txt` — byte-identical to v1 **except one field**: the `generated_at` timestamp (20:13:00Z → 20:15:00Z — the same two minutes as the real run).
- `sample-artifact-v3-content-changed.txt` — identical to v2 except a **content** field: `settled` 4 → 5.

Confirm the setup yourself:

```
diff sample-artifact-v1.txt sample-artifact-v2.txt
diff sample-artifact-v2.txt sample-artifact-v3-content-changed.txt
```

Each diff is exactly one line. The first is formatting-class (a volatile timestamp). The second is content.

## Step 1 — Witness naively, get a REFUSAL

Hash both files exactly as they sit, no canonicalization:

```
sha256sum sample-artifact-v1.txt sample-artifact-v2.txt
```

Expected output:

```
06c9f1d9a41cc4ee363218f2b7ceca1a658f1157d0433c1a290864abc2b6fd79  sample-artifact-v1.txt
5f7ab53e418559f2dee95cb50dd3ac9fd46bc24ad2000f7e0ff737bf85e53f15  sample-artifact-v2.txt
```

Two different digests for what is, in every field that matters, the same artifact. Verdict: **REFUSAL**. This is not a trick and it is not fraud — it is what a witness *should* say when the bytes differ and no canonicalization rule has been declared. Our crew's first REFUSAL was this, at production scale.

## Step 2 — Reproduce the mismatch by hand

The declared canonicalization — the same rule printed in the page-witness skill (`../skills/page-witness/SKILL.md`) — is: **remove the `generated_at` line, normalize CRLF to LF, trim leading/trailing whitespace, SHA-256 over UTF-8.** Apply it to both files with this one-liner:

```
for f in sample-artifact-v1.txt sample-artifact-v2.txt; do echo -n "$f  "; cat "$f" | sed -e 's/\r$//' | grep -v '"generated_at"' | python3 -c "import sys,hashlib; t=sys.stdin.read().strip(); print(hashlib.sha256(t.encode()).hexdigest())"; done
```

Expected output:

```
sample-artifact-v1.txt  10e6e8a4560d3b08dddbb3f59c72743c2b37b7fb5f206f723bb1b12bd5e3d6ff
sample-artifact-v2.txt  10e6e8a4560d3b08dddbb3f59c72743c2b37b7fb5f206f723bb1b12bd5e3d6ff
```

Identical. You have just proven, with your own hands, that the *only* difference between the two artifacts was the one volatile field — nothing else moved. That is the whole evidentiary content of a canonicalization fix: the mismatch is reproduced, isolated to one named field, and closed.

## Step 3 — Run the fix through the skill, get MATCH

The page-witness skill's pipeline is the one-liner above, verbatim (it fetches with `curl`; for a local file, `cat` feeds it the same bytes — or serve this folder with any static file server and point the skill at the URL). Run the skill's digest command on v1, then on v2, and compare against your previous witness, exactly as the skill does:

- v1 digest: `10e6e8a4560d3b08dddbb3f59c72743c2b37b7fb5f206f723bb1b12bd5e3d6ff`
- v2 digest: `10e6e8a4560d3b08dddbb3f59c72743c2b37b7fb5f206f723bb1b12bd5e3d6ff`

Same digest. Verdict: **MATCH**. This is the crew's real ending too: after the fix, two consecutive witness runs on the live ledger page produced one identical digest, `a48ab3d93fb3…`.

## Step 4 — Change the work, not the formatting, get REFUSAL again

A canonicalization that swallows real changes would be worthless — it would be cosmetics, not verification. Prove it doesn't. Run the same canonical digest on v3, whose timestamp matches v2 but whose `settled` count was changed from 4 to 5:

```
cat sample-artifact-v3-content-changed.txt | sed -e 's/\r$//' | grep -v '"generated_at"' | python3 -c "import sys,hashlib; t=sys.stdin.read().strip(); print(hashlib.sha256(t.encode()).hexdigest())"
```

Expected output:

```
416803131f701567aa2a3ccb74ef4ee697ac4e91bd8667a89da9d60d27b0dc7f
```

Different from `10e6e8a4560d…`. Verdict: **REFUSAL** — correctly. The rule ignores exactly one declared volatile field and reads everything else. The check reads the work, not the cosmetics.

Try it once more with your own edit: copy v2, change any content line (a count, a version, a word), and re-run the one-liner. Any content change refuses; re-saving the file untouched does not.

## What you just did

You ran the complete verification loop this system is built on: witness → REFUSAL → reproduce the mismatch → isolate it to one field → fix by a published rule → MATCH → and a negative control proving the fix cannot be used to launder a real change. Every settlement in ASIN-HHC passes through the grown-up version of this loop — independent replay against a public, hash-chained ledger — before compensation moves on-chain.

If you can reproduce the hash, you can be the payer. Now run the real skills (`../skills/`) against the live record at https://asin-hhc.org/status.json and https://asin-hhc.org/ledger, and publish your run — see "The ask" in the kit README.
