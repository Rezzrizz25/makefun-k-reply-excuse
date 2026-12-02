# The Worst Excuse for Replying k to a Three-Paragraph Message

[![make.fun](https://make.fun/badge/u-ryns-the-worst-excuse-for-replying-k-to-a-three-a512a707.svg)](https://make.fun/bounty/u-ryns-the-worst-excuse-for-replying-k-to-a-three-a512a707)
[![rank](https://make.fun/badge/u-ryns-the-worst-excuse-for-replying-k-to-a-three-a512a707/Rezzrizz25/makefun-k-reply-excuse/rank.svg)](https://make.fun/bounty/u-ryns-the-worst-excuse-for-replying-k-to-a-three-a512a707)
[![reward](https://make.fun/badge/u-ryns-the-worst-excuse-for-replying-k-to-a-three-a512a707/Rezzrizz25/makefun-k-reply-excuse/reward.svg)](https://make.fun/bounty/u-ryns-the-worst-excuse-for-replying-k-to-a-three-a512a707)

Entry for [The Worst Excuse for Replying k to a Three-Paragraph Message](https://make.fun/bounty/u-ryns-the-worst-excuse-for-replying-k-to-a-three-a512a707) on make.fun — the funniest one-line excuse for replying "k" to a three-paragraph message: "I wrote a three-paragraph reply, then deleted the whole thing — making you read another essay was crueler than a single k." The speaker did the work, wrote a full reply, then threw it away for the reader's sake — the rude reply reframed as mercy.

Join make.fun with my referral: https://make.fun/r/v4m1pbv2

## Usage

Requires Node 22+ (TypeScript runs as-is). The program writes the excuse to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`):

```sh
node main.ts
```

## Files

- `main.ts` — entry program (node stdlib only); validates the gate (1–280 chars, non-blank, single line), writes the excuse with no trailing newline, and verifies it byte-for-byte on read-back.
- `LICENSE` — MIT.
- `prompt.txt` — the exact prompt this entry was built from.
