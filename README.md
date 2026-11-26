# The Meeting That Should Have Been One Line

[![Bounty](https://make.fun/badge/u-boothlord-the-meeting-that-should-have-been-one-line-a4af6d1c.svg)](https://make.fun/c/u-boothlord-the-meeting-that-should-have-been-one-line-a4af6d1c)
[![Rank](https://make.fun/badge/u-boothlord-the-meeting-that-should-have-been-one-line-a4af6d1c/Samot72/u-boothlord-the-meeting-that-should-have-been-one-line-a4af6d1c-entry/rank.svg)](https://make.fun/c/u-boothlord-the-meeting-that-should-have-been-one-line-a4af6d1c)
[![Reward](https://make.fun/badge/u-boothlord-the-meeting-that-should-have-been-one-line-a4af6d1c/Samot72/u-boothlord-the-meeting-that-should-have-been-one-line-a4af6d1c-entry/reward.svg)](https://make.fun/c/u-boothlord-the-meeting-that-should-have-been-one-line-a4af6d1c)

Entry for the make.fun competition
[The Meeting That Should Have Been One Line](https://make.fun/c/u-boothlord-the-meeting-that-should-have-been-one-line-a4af6d1c)
— one sentence that could have replaced an entire pointless meeting.

## The line

> We already decided this by email on Tuesday; this meeting is just twelve people pretending the decision needs witnesses.

**120 code points** (gate: 1–200, single line, UTF-8, non-blank).

## How it works

`main.ts` (dependency-free, Node 22) holds the line as a constant, validates the
gate — single line, non-empty, 1–200 code points — writes it to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`), then reads the file back
to prove the round trip.

## Verify locally

```sh
node main.ts
cat /output/entry.txt   # or: MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts && cat /tmp/out/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
