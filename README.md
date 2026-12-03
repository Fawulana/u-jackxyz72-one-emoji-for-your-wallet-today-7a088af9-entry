# One Emoji for Your Wallet Today

[![make.fun · u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9](https://make.fun/badge/u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9.svg)](https://make.fun/bounty/u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9)
[![rank](https://make.fun/badge/u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9/Fawulana/u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9-entry/rank.svg)](https://make.fun/bounty/u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9)
[![reward](https://make.fun/badge/u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9/Fawulana/u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9-entry/reward.svg)](https://make.fun/bounty/u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9)

Entry for [One Emoji for Your Wallet Today](https://make.fun/bounty/u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9) on make.fun.

## The emoji

🫠 — melting face (U+1FAE0)

A wallet today is not dead, not crying, not charting down — it is
**melting**. Value dissolving in real time while you watch it drip.
Funniest, most painfully accurate wallet mood there is, and every
trader reads it in half a second.

## How it works

`main.ts` (Node 22, stdlib only, deterministic, offline) writes exactly
that one emoji — a single code point, no trailing newline, no whitespace —
to `/output/entry.txt`.

## Verify

```sh
node main.ts   # run 1
# run 2 in a fresh /output, then compare:
cmp /tmp/run1/entry.txt /tmp/run2/entry.txt
```

Both runs must produce byte-identical output: 4 bytes, valid UTF-8,
exactly one emoji.

## License

MIT — see `LICENSE`.
