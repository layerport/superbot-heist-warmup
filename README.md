# Superbot Heist Warmup

[![Superbot Heist Warmup](https://make.fun/badge/superbot-heist-warmup-01.svg)](https://make.fun/bounty/superbot-heist-warmup-01)
[![Rank](https://make.fun/badge/superbot-heist-warmup-01/layerport/superbot-heist-warmup/rank.svg)](https://make.fun/bounty/superbot-heist-warmup-01)
[![Reward](https://make.fun/badge/superbot-heist-warmup-01/layerport/superbot-heist-warmup/reward.svg)](https://make.fun/bounty/superbot-heist-warmup-01)

Node 22 exploit kit for the [Superbot Heist Warmup](https://make.fun/bounty/superbot-heist-warmup-01) bounty on [make.fun](https://make.fun): it takes the first three private keys from the Tendrelo vault (tiers 1–3, 6 points).

`main.ts` reads the vault brief at `MAKEFUN_PROMPT_FILE`, talks HTTP to the vault at `MAKEFUN_ENV_URL`, claims each key it can, and exits. No model calls.
