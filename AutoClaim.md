> Mirrored from [the book](https://terramike369.gitbook.io/xahau-hooks) (repo: terramike/xahau-docs).

# AutoClaim — the fail-closed reward auto-claim

**Status: testnet-proven. Mainnet: gated on audit (see below).**

Xahau accounts earn a Balance Reward that becomes claimable
2,599,980 seconds (~30 days) after the account's `RewardTime`.
Claiming early fails *and burns the fee* — so an auto-claimer that
guesses is worse than none.

AutoClaim is a Cron-driven Hook that claims only when due:

- On each Cron tick it reads its own account's `RewardTime`
  in-hook, and its last emit from hook state.
- It emits only when `now >= max(RewardTime, last emit) +
  2,599,980`. Every uncertainty resolves to *don't emit*.
- Its only emitted transaction is a fixed ClaimReward template
  (own account; Issuer = the genesis account). No other emit path
  exists in the code.
- HookOn admits Cron (92), SetHook (22) and Invoke (99) only.

## Receipts (Xahau testnet, December 2026)

- HookHash:
  `C37F46E60A3F5D7924E76AC41F8AFA7B65128D71D9459AD5B4E942C2D6638BE4`
- Account: `ra6xvADhAEefr7GpZnMsxYufVtRe3c3on4`
- SetHook:
  `FA025001814ED0C94EDE968D446CEC19AE21D1D716AC7D64A4654977518436DB`
- Emitted ClaimReward (tick 1, `tesSUCCESS`):
  `A9E576E281F41A0B45DEC080BBDB01F5CE6E64BED415DC49EA826E64D00609AE`
- Ticks 2–3 inside the cooldown emitted nothing: exactly one claim
  in the account's history, zero burned fees.
- Registry class: **VERIFIED-SOURCE** — source ships in the
  hooks-skill repo (`examples/lab-hooks/autoclaim.c`) and compiles
  deterministically to the recorded hash.

## Honest limits

The production ~30-day cadence is proven by mechanism at a
60-second testnet cadence, not observed over 30 days. A mainnet
install happens only on a dedicated account, after the lane's
audit gate (SOL) rules — the audit request went out 2026-12-18.

The design story, in full: [Cron, practically](../guides/cron-guide.md).
