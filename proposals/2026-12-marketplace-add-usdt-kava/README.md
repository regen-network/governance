# Add Kava USDT (USDT.kava) to the Marketplace Currency List

> **Status: held, and not recommended for submission at present.** The IBC link between Regen and Kava has expired on both sides and never carried a transfer. The amount of USDT on Kava has also fallen sharply this year. The `bank_denom` in [proposal.json](./proposal.json) is a placeholder that the chain refuses. See [Assessment](#assessment) and [Before this is submitted](#before-this-is-submitted).

This proposal would add one currency to the allow list of the ecocredit marketplace: USDT issued natively on Kava by Tether, shown as USDT.kava.

- A Yes result means sellers can price new sell orders in USDT.kava, and buyers can pay for those orders in it. Existing sell orders are not changed.
- A No result leaves the allow list as it is.

Forum discussion: FORUM_POST_URL

## Background

USDC.axl is the only stablecoin on the allow list that buyers can pay with on-chain today. Axelar is discontinuing its integration with Regen, and holders have until 14 January 2027 to send assets back ([Axelar's announcement](https://www.axelar.network/blog/discontinuing-23-chain-integrations)). A separate proposal removes USDC.axl and USDC.grv from the list ([pull request 18](https://github.com/regen-network/governance/pull/18)).

[Injective USDC](../2026-12-marketplace-add-usdc-inj/README.md) is the main candidate to replace it. USDT from Kava would be a second option, from a different issuer and over a different link.

## What the proposal does

One `MsgAddAllowedDenom` message, sent by the governance module (see [proposal.json](./proposal.json)):

| Field | Value |
|---|---|
| Display name | `USDT.kava` (not used on the allow list today) |
| Bank denom | Held: `ibc/` plus a hash that depends on which channel is used |
| Base denom on Kava | `erc20/tether/usdt` (all lower case) |
| Exponent | 6 |

Tether issues USDT on Kava as a token contract. Kava converts it one-to-one into `erc20/tether/usdt`, the form that can move over IBC.

## Assessment

As of 15 December 2026, against the [criteria the community adopted in 2022](../2022-07-currency-allow-list/README.md):

| Criterion | Assessment |
|---|---|
| Is it a currency? | **Yes.** A US dollar stablecoin issued by Tether, which lists Kava among its [supported protocols](https://tether.to/en/supported-protocols/). |
| Is it IBC compatible? | **Yes, but not connected to Regen.** A Regen–Kava channel exists, but it has not been relayed since May 2023. Its clients have expired on both chains, and no transfer was ever completed over it. |
| Is it liquid, stable and safe to use? | **Not shown.** It tracks the dollar, but the amount in circulation on Kava fell by about three quarters during 2026, and Tether minted no new USDT there (Tether's published figures, listed under "Cosmos": [now](https://app.tether.to/transparency.json) and [on 1 January](https://web.archive.org/web/20260101012313/https://app.tether.to/transparency.json)). Only about 7% of what remains is in the form that moves over IBC. That is about 3% of the supply of Injective USDC. |
| Is onboarding good for people new to crypto? | **Not shown.** There is no working route to Regen to test, and Skip:Go, a routing tool used by Cosmos wallets, does not list it on Regen. |

On the two added principles, USDT is a general-purpose dollar currency with no specific tie to ecological regeneration.

Kava's lending application was exploited in November 2026. Reports say the incident was confined to that application and did not compromise the Kava chain ([CryptoSlate](https://cryptoslate.com/kava-moves-to-shut-down-lending-platform-after-hackers-drain-nearly-4-million/)). We found no report that USDT on Kava was affected.

**Recommendation:** add Injective USDC first, and leave this proposal unsubmitted for now. A second dollar currency needs a second IBC link that someone has to keep running, and it splits listings across more currencies, which the 2022 criteria set out to avoid. It would be worth taking up if a relayer commits to the Regen–Kava link and buyers or sellers ask for USDT.

## Before this is submitted

All of these must be true:

1. **There is a reason to add it.** Buyers or sellers have asked for USDT in the forum thread, and the amount of USDT on Kava is no longer falling.
2. **The link works and is looked after.** The IBC clients are active on both chains, a relayer has committed to running the link, and someone is alerted well before either client can expire. There are two ways to get there:
   - Open a new connection and channel. This needs no vote on either chain. Nothing is lost, because the old channel never carried a transfer.
   - Recover the expired clients. This needs a governance vote on both Regen and Kava.
3. **A test transfer has confirmed the denom.** A small amount of Kava USDT has arrived on Regen, and its trace shows the base denom above with a single hop over the channel chosen in step 2. The two options give different hashes. USDT that comes through another chain arrives as a different denom again.
4. **The placeholders are filled in.** The confirmed hash is in `bank_denom` and in the summary, Regen's channel number is in the summary, and `FORUM_POST_URL` is replaced here and in `metadata`.
5. **Tether still supports Kava**, and `USDT.kava` is not on the live allow list.
6. **The path for buyers works.** The route has been tested and reported on in the forum thread. The channel and asset are in the [Cosmos chain registry](https://github.com/cosmos/chain-registry), which wallets and routing tools read.
7. **The marketplace app is ready** (next section).

The confirmed hash matters because the chain does not check that a denom exists when it is added ([`msg_add_allowed_denom.go`](https://github.com/regen-network/regen-ledger/blob/v7.4.0/x/ecocredit/marketplace/keeper/msg_add_allowed_denom.go#L32-L44)). A well-formed but wrong hash would list a currency nobody can hold. The placeholder is not a valid denom ([`state_allowed_denom.go`](https://github.com/regen-network/regen-ledger/blob/v7.4.0/x/ecocredit/marketplace/types/v1/state_allowed_denom.go#L16-L18)), so a submission by mistake is refused ([`proposal.go`](https://github.com/cosmos/cosmos-sdk/blob/v0.53.9/x/gov/keeper/proposal.go#L46-L51)).

To work out the expected hash, replace `channel-N` with Regen's side of the channel. The result must match the test transfer:

```
printf 'transfer/channel-N/erc20/tether/usdt' | shasum -a 256 | tr a-f A-F
```

With `channel-143`, Osmosis's channel to Kava, this gives `4ABBEF4C8926DDDB320AE5188CFD63267ABBCEFC0583E4AE05D6E5AA2401DDAB`, which is the Kava USDT denom on Osmosis.

## Marketplace app changes

In [regen-web](https://github.com/regen-network/regen-web), following its [guide to adding a denom](https://github.com/regen-network/regen-web/blob/dev/docs/adding-denom.md):

- [`allowedBaseDenoms.ts`](https://github.com/regen-network/regen-web/blob/dev/web-marketplace/src/config/allowedBaseDenoms.ts): add the base denom and include it in `USD_DENOMS`. Leave it out of `UPPERCASE_DENOM`, which would show it as "USDT.KAVA".
- [`coingecko.ts`](https://github.com/regen-network/regen-web/blob/dev/web-marketplace/src/lib/coingecko.ts): add `tether` to `GECKO_TOKEN_IDS` and map the base denom to it. The app does not fetch a USDT price today.
- [`DenomIcon.tsx`](https://github.com/regen-network/regen-web/blob/dev/web-marketplace/src/components/molecules/DenomIcon/DenomIcon.tsx): add a USDT icon and map it to the base denom. The app has none today.

## Timing

No date is set. This proposal has no forum thread yet, and the [guidelines](../../README.md#guidelines) ask for at least a week of discussion before anything goes on chain.

## Verifying

- Allow list: `regen q ecocredit allowed-denoms`, or `GET /regen/ecocredit/marketplace/v1/allowed-denoms`
- The expired link, on Regen: `GET /ibc/core/client/v1/client_status/07-tendermint-136` and `GET /ibc/core/channel/v1/channels/channel-120/ports/transfer/next_sequence_send` (1 means Regen never sent anything over it)
- The expired link, on Kava: `GET /ibc/core/client/v1/client_status/07-tendermint-103` (channel-104)
- USDT in IBC form on Kava: `GET /cosmos/bank/v1beta1/supply/by_denom?denom=erc20/tether/usdt`
- Denom trace after the test transfer: `GET /ibc/apps/transfer/v1/denoms/{hash}`
