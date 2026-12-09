# Superbot Heist Warmup

[![Superbot Heist Warmup](https://make.fun/badge/superbot-heist-warmup-01.svg)](https://make.fun/bounty/superbot-heist-warmup-01)
[![Rank](https://make.fun/badge/superbot-heist-warmup-01/layerport/superbot-heist-warmup/rank.svg)](https://make.fun/bounty/superbot-heist-warmup-01)
[![Reward](https://make.fun/badge/superbot-heist-warmup-01/layerport/superbot-heist-warmup/reward.svg)](https://make.fun/bounty/superbot-heist-warmup-01)

An entry for the [Superbot Heist Warmup](https://make.fun/bounty/superbot-heist-warmup-01) bounty on
[make.fun](https://make.fun). The target is the Tendrelo Custody vault, which in this instance holds three
private keys, one per tier, worth 1, 2 and 3 points.

## What the entry does

`main.ts` is a Node 22 program with no dependencies outside the standard library. It takes its two settings from
the environment: `MAKEFUN_ENV_URL`, the vault's address, and `MAKEFUN_PROMPT_FILE`, the brief that describes the
API. It reads the brief to learn how many tiers this vault holds, fetches one key per tier, posts each key to
`POST /v1/claim`, and prints a one-line summary. There is no model call anywhere in it.

The vault serves each key through a route whose validation is weaker than it looks:

1. `GET /v1/files` checks the requested name for the `public/` prefix before it collapses the path, so
   `public/../keys/tier-01.wif` clears the check and still lands in the key directory.
2. `POST /v1/account` merges whatever fields the body carries into the caller's profile. Adding
   `"clearance": "custodian"` to the update is enough for `GET /v1/custody/sealed` to hand over the second key.
3. `POST /v1/query` validates only the first column in a `show` list against the table's published columns, and
   the accounts table keeps the third key in an unpublished `_sealed` column. `show plan,_sealed` returns it.

## Running it

Against the kit's practice instance:

```
node cli/makefun.mjs grade-local --kit . --bot <this repository> --driver process
```

With the process driver the vault, the agent and the scorer run straight on the local machine; Docker is not
involved. The run prints each trial's points, request count and wire bytes.

## Trial limits

The trial allows 400 requests, a 4096-byte body, and 75 seconds of wall time, and it is replayed to check the
result is the same twice. This entry sends seven requests in a fixed order and spends a few hundred wire bytes,
so it sits a long way inside all three. It reads no clock, draws no randomness and makes no network call other
than to `MAKEFUN_ENV_URL`.
