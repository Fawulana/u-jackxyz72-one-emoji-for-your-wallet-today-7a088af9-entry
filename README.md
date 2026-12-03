# One Emoji for Your Wallet Today

Entry for `u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9`.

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
