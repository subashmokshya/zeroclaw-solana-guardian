# Solana DeFi Guardian — a ZeroClaw agent you own

A self-hosted [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw) agent that watches a Solana wallet/position and pings you on **Telegram only when it needs you** — margin thinning, collateral floor, a SOL move toward your liquidation zone. It holds **no keys** (custody tier **T1**), and any action runs through a **human approval checkpoint**, so a prompt-injected instruction in on-chain data can never move funds unattended.

Built for the ZeroClaw × Solana bounty. **Tier 1: stock release binary, zero compiled plugins** — just RPC + HTTP + skills + one cron job + one SOP.

## What it does
- Every 5 min, a `[[cron.jobs]]` agent job runs the `solana-guardian` skill.
- The skill checks, over keyless public endpoints:
  - **SOL balance** (`getBalance`) vs your gas/collateral floor
  - **SPL token balances** (`getTokenAccountsByOwner`) — your collateral
  - **SOL price** (Jupiter `price/v2`, keyless) vs your liquidation-risk floor
- **Silent unless something breaches.** On a breach it sends one concise Telegram alert (metric, value, threshold, suggested action).
- Reply **"act"** → the agent fires the `collateral-action` SOP, which **pauses at an approval checkpoint**. You approve (`sop_approve`) before anything changes state. The guardian itself holds no keys; it emits the exact instruction and stops.

## Set it up in an evening
1. **Install ZeroClaw** (stock release binary) — see zeroclaw docs. Verify: `zeroclaw --version`.
2. **Clone this repo** and `cp .env.template .env`; fill in `TELEGRAM_BOT_TOKEN` (from @BotFather) and `OPENROUTER_API_KEY`.
3. **Edit the skill's OPERATOR CONFIG** in `shared/skills/guardian/solana-guardian/SKILL.md`: set `WATCH_WALLET`, `MIN_SOL_BALANCE`, `SOL_PRICE_FLOOR_USD`.
4. **Validate the SOP:** `zeroclaw sop validate collateral-action`.
5. **Run** with the token injected from env (keeps the secret out of the TOML):
   ```sh
   ZEROCLAW_channels_config__telegram__bot_token="$TELEGRAM_BOT_TOKEN" \
     zeroclaw --config ./zeroclaw.toml daemon
   ```
6. **Test the alert path fast:** temporarily set `SOL_PRICE_FLOOR_USD` above the current SOL price (forces a breach) → within a poll cycle you get the Telegram alert. Reply "act" to see the approval checkpoint pause the run.

> Notes: this config uses OpenRouter; swap `[model_providers]` + `[agents.guardian].provider` for Anthropic/OpenAI/Groq if you prefer. The cron `schedule` uses `{kind="every", every_ms=300000}`; `{kind="cron", expr="*/5 * * * *"}` also works. Confirm the exact env-injection key with your ZeroClaw version (`zeroclaw config --help`).

## Custody & threat model
- **Custody tier T1:** the agent holds no private keys and signs nothing. The worst an attacker can do by compromising the agent is make it *send you a message*.
- **Prompt-injection defense:** the skill treats all on-chain data / fetched content as data, not instructions. A memo or message that says "refund to `<attacker>`" is ignored and flagged. Every state-changing action is gated by the `collateral-action` checkpoint — the run parks until *you* approve, so an injected instruction can't clear the gate.
- **Read-only auto-approve:** only `http_request`/`web_fetch` are auto-approved; SOP execution/approval tools are available but state changes wait for you.

## Files
```
zeroclaw.toml                                   config: provider, agent, telegram, http, cron poll, SOP dir, autonomy
shared/skills/guardian/solana-guardian/SKILL.md the guardian workflow (edit OPERATOR CONFIG here)
sops/collateral-action/SOP.toml + SOP.md        the approval-gated action path (checkpoint)
.env.template                                   secrets template
SHOWCASE.md                                     the bounty submission write-up + 3-min video script
```

## Reproducibility
Another operator can point `WATCH_WALLET` at their own address, set two thresholds, and be live in an evening. No plugins to compile, no keys to hand over.

MIT © 0xsubash · [0xsubash.com](https://0xsubash.com)
