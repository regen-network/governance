# Add Injective USDC (USDC.inj) to the Marketplace Currency List

> **Status: held. Do not submit yet.** There is no direct IBC channel between Regen and Injective, so the denom this proposal must name does not exist yet. The `bank_denom` in [proposal.json](./proposal.json) is a placeholder that the chain refuses. See [Before this is submitted](#before-this-is-submitted).

This proposal adds one currency to the allow list of the ecocredit marketplace: USDC issued natively on Injective, shown as USDC.inj.

- A Yes result means sellers can price new sell orders in USDC.inj, and buyers can pay for those orders in it. Existing sell orders are not changed.
- A No result leaves the allow list as it is.

Forum discussion: [Bringing USDC back to the Regen Marketplace through Injective](https://forum.regen.network/t/bringing-usdc-back-to-the-regen-marketplace-through-injective-the-path-and-what-has-to-be-true/778)

## Background

USDC.axl is the only stablecoin on the allow list that buyers can pay with on-chain today. Axelar is discontinuing its integration with Regen, and holders have until 14 January 2027 to send assets back ([Axelar's announcement](https://www.axelar.network/blog/discontinuing-23-chain-integrations)). A separate proposal removes USDC.axl and USDC.grv from the list ([pull request 18](https://github.com/regen-network/governance/pull/18)).

The earlier plan was USDC from Noble ([proposal 43](https://www.mintscan.io/regen/proposals/43)). Circle is now ending support for USDC on Noble ([Circle](https://www.circle.com/blog/circle-is-discontinuing-support-for-usdc-and-cctp-v1-on-noble)), so that route is closed. Circle issues USDC natively on Injective ([Circle's contract list](https://developers.circle.com/stablecoins/usdc-contract-addresses)), and Injective describes it as the standard USDC for Cosmos chains ([Injective](https://injective.com/blog/injective-usdc-canonical-standard)).

## What the proposal does

One `MsgAddAllowedDenom` message, sent by the governance module (see [proposal.json](./proposal.json)):

| Field | Value |
|---|---|
| Display name | `USDC.inj` |
| Bank denom | Held: `ibc/` plus a hash that depends on the new channel's number |
| Base denom on Injective | `erc20:0xa00C59fF5a080D2b954d0c75e46E22a0c371235a` (capital letters matter) |
| Exponent | 6 |

The display name cannot be `usdc`. That name belongs to the entry behind card-priced listings, and display names must be unique ([`state.proto`](https://github.com/regen-network/regen-ledger/blob/v7.4.0/proto/regen/ecocredit/marketplace/v1/state.proto#L70-L79)). Proposal 43 used `usdc`, passed its vote, and then failed when it ran.

## Currency criteria

Assessed against the [criteria the community adopted in 2022](../2022-07-currency-allow-list/README.md), as of 15 December 2026:

| Criterion | Assessment |
|---|---|
| Is it a currency? | **Yes.** A US dollar stablecoin issued by Circle. |
| Is it IBC compatible? | **Yes, but not connected to Regen.** It already moves over IBC to other chains, including Osmosis. Regen has no Injective client, connection or channel yet. |
| Is it liquid, stable and safe to use? | **Liquid and stable: yes. Safe on Regen: depends on the link.** It is issued directly by Circle, not wrapped by a bridge. If nobody relays the link and it lapses, holders cannot move USDC.inj off Regen until it is restored. |
| Is onboarding good for people new to crypto? | **Not shown yet.** It needs a test of the full path from a card or an exchange to USDC.inj on Regen. |

On the two added principles, USDC is a general-purpose dollar currency with no specific tie to ecological regeneration. The case for it is practical: it lets people pay for ecocredits on-chain in dollars.

## Before this is submitted

All of these must be true:

1. **The link is open and looked after.** A direct Regen–Injective channel exists, the IBC clients are active on both chains, a relayer has committed to running it, and someone is alerted well before either client can expire.
2. **A test transfer has confirmed the denom.** A small amount of Injective USDC has arrived on Regen, and its trace shows the base denom above with a single hop over the new channel. USDC that comes through another chain arrives as a different denom.
3. **The placeholders are filled in.** The confirmed hash is in `bank_denom` and in the summary, and Regen's channel number is in the summary.
4. **The display name is still free.** `USDC.inj` is not on the live allow list.
5. **The path for buyers works.** The route has been tested and reported on in the forum thread. The channel and asset are in the [Cosmos chain registry](https://github.com/cosmos/chain-registry), which wallets and routing tools read.
6. **The marketplace app is ready** (next section).

The confirmed hash matters because the chain does not check that a denom exists when it is added ([`msg_add_allowed_denom.go`](https://github.com/regen-network/regen-ledger/blob/v7.4.0/x/ecocredit/marketplace/keeper/msg_add_allowed_denom.go#L32-L44)). A well-formed but wrong hash would list a currency nobody can hold. The placeholder is not a valid denom ([`state_allowed_denom.go`](https://github.com/regen-network/regen-ledger/blob/v7.4.0/x/ecocredit/marketplace/types/v1/state_allowed_denom.go#L16-L18)), so a submission by mistake is refused ([`proposal.go`](https://github.com/cosmos/cosmos-sdk/blob/v0.53.9/x/gov/keeper/proposal.go#L46-L51)).

To work out the expected hash, replace `channel-N` with Regen's side of the new channel. The result must match the test transfer:

```
printf 'transfer/channel-N/erc20:0xa00C59fF5a080D2b954d0c75e46E22a0c371235a' | shasum -a 256 | tr a-f A-F
```

With `channel-122`, Osmosis's channel to Injective, this gives `794C7D7F3B857713878A3A1927251FA6AC1EEE520424C1F6FAFE9BA26D476138`, which is the Injective USDC denom on Osmosis.

## Marketplace app changes

In [regen-web](https://github.com/regen-network/regen-web), following its [guide to adding a denom](https://github.com/regen-network/regen-web/blob/dev/docs/adding-denom.md):

- [`allowedBaseDenoms.ts`](https://github.com/regen-network/regen-web/blob/dev/web-marketplace/src/config/allowedBaseDenoms.ts): add the base denom and include it in `USD_DENOMS`. Leave it out of `UPPERCASE_DENOM`, which would show it as "USDC.INJ".
- [`coingecko.ts`](https://github.com/regen-network/regen-web/blob/dev/web-marketplace/src/lib/coingecko.ts): map the base denom to `usd-coin`, which the app already fetches.
- [`DenomIcon.tsx`](https://github.com/regen-network/regen-web/blob/dev/web-marketplace/src/components/molecules/DenomIcon/DenomIcon.tsx): add an icon and map it to the base denom.

## Timing

No date is set. The channel and the test transfer come first, then a 7-day vote. The forum thread opened on 15 December 2026, which starts the week of discussion the [guidelines](../../README.md#guidelines) ask for.

## Verifying

- Allow list: `regen q ecocredit allowed-denoms`, or `GET /regen/ecocredit/marketplace/v1/allowed-denoms`
- IBC clients on Regen, by chain ID: `GET /ibc/core/client/v1/client_states` (look for `injective-1`)
- Denom trace after the test transfer: `GET /ibc/apps/transfer/v1/denoms/{hash}`
