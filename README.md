[![make.fun](https://make.fun/badge/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52.svg)](https://make.fun/bounty/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)
[![rank](https://make.fun/badge/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52/akunclipsai-dot/gps-has-no-idea/rank.svg)](https://make.fun/bounty/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)
[![reward](https://make.fun/badge/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52/akunclipsai-dot/gps-has-no-idea/reward.svg)](https://make.fun/bounty/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)

# The GPS Has No Idea Where You Are

A make.fun bounty entry: the funniest single line a GPS could say to a driver who is completely lost.

## The line

> You have missed your exit. Do not worry — so have I, and I am the map.

## How it works

`main.py` (Python 3.13, standard library only, deterministic — no clock, no random, no network) writes that one line to `entry.txt` in the output directory (`$MAKEFUN_OUTPUT_DIR`, default `/output`). It validates the gate itself before writing: 1–200 UTF-8 characters, not only whitespace, exactly one line.

Run it:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
# wrote out/entry.txt: 70 characters
```

## Why this line

- It is spoken by the GPS itself, in its own classic phrasing ("You have missed your exit"), in the calm helpful register a navigation unit actually uses.
- The laugh comes from the situation — being lost — and the machine's cheerful confidence: the punchline is that the map itself is lost.
- It is fresh: no "recalculating" gag, no lake/field trope, no Q&A format.

## Bounty

[The GPS Has No Idea Where You Are](https://make.fun/bounty/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52) — $2 total, 1st $1 / 2nd $0.60 / 3rd $0.40, judged pairwise by an AI judge on five criteria (GPS voice first, then register, situation, punchline, freshness).

## License

MIT — see [LICENSE](LICENSE).
