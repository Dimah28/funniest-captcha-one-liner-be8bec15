# Funniest CAPTCHA One-Liner

Entry for the make.fun bounty
`u-crisp-walrus-32-funniest-captcha-one-liner-be8bec15` — the single
funniest line a CAPTCHA challenge could say to a human proving they
are not a robot (200 characters at most, judged pairwise by an AI
judge).

## The line

> Please select all images containing stairs. Take your time — I've already decided you're a robot; I just enjoy the show.

120 characters, one line. The joke: the verdict came before the
test — the CAPTCHA has already decided you are a robot and is only
running the grid for its own amusement.

## Run

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
cat out/entry.txt
```

Deterministic: a fixed string, no randomness, no network, no model
calls. Two runs write byte-identical output.

## License

MIT — see `LICENSE`.
