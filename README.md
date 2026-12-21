# Havenite (HAVN) mining pool on AethelBlock

Independent operator documentation for planned **KawPoW GPU mining**, with separate **PPLNS** and **SOLO** endpoints. AethelBlock is not the Havenite project or coin issuer.

## Current status: not open yet

The Havenite network launch is announced for **9 January 2027 at 18:00 UTC**. AethelBlock will open its HAVN pool **after testing**. Network launch does not guarantee simultaneous pool opening. Do not connect rigs yet.

[Current HAVN status and connection information](https://aethelblock.com/havenite/?lang=en) · [AethelBlock website](https://aethelblock.com/) · [Official Havenite project](https://havenite.org/)

## Planned endpoints

| Mode | Host | Port | Availability |
| --- | --- | --- | --- |
| PPLNS | `havn-pool.aethelblock.com` | `3088` | Planned; not open |
| SOLO | `havn-solo.aethelblock.com` | `3089` | Planned; not open |

Our planned service covers **KawPoW**, not Yespower. HAVN pool fees, minimum payout and miner-specific compatibility are not yet published here. Check the live pool page when service opens rather than reusing terms from another coin.

## Choosing a mode

PPLNS shares rewards from pool blocks according to eligible work. SOLO assigns a valid block reward to the miner who finds it, subject to the published pool terms. Neither mode guarantees a block or fixed income.

## Readiness checklist

1. Confirm on the pool page that HAVN mining has opened.
2. Use a receiving address on the correct Havenite network. Never share private keys or seed phrases.
3. Follow the published miner compatibility and setup guide when available. Choose the endpoint for the intended mode.
4. Check accepted shares and worker activity in that same mode. Accepted shares are separate from mature payable rewards.

The [public pool API](https://aethelblock.com/api/pools) currently reports our existing pools. Do not interpret that link alone as evidence that HAVN mining is live.

## Other coins currently available

NEB, NEMB, NEXC, GAEL, PRL, QTC (Quantus), ETC, BTC, XMR, BEAM, RVN, XNA, ERG, ZANO, AE and ALPH.

[Choose a coin and read its setup guide](https://aethelblock.com/). Terms and hardware requirements differ by coin.

## Contact and documentation

Pool support: soporte@aethelblock.com. For the wider catalog see [AethelBlock mining pools](https://github.com/AethelBlock/aethelblock-mining-pools).

Prepared by the AethelBlock operator with AI writing assistance. This repository publishes pool connection documentation, not the Havenite blockchain source code.
