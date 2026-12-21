# Remove USDC.axl and USDC.grv from the Marketplace Currency List

This proposal removes two currencies from the allow list of the ecocredit marketplace: USDC.axl (USDC bridged through Axelar) and USDC.grv (USDC bridged through Gravity Bridge).

- A Yes result means no new sell orders can be priced in USDC.axl or USDC.grv. Sell orders already open are not cancelled or changed, and no balances are touched.
- A No result leaves both currencies on the list.

Forum discussion: https://forum.regen.network/t/urgent-stable-coin-channel-update/776

## Background

Axelar governance has approved discontinuing Axelar's integration with Regen, along with 22 other chains ([Axelar proposal 514](https://www.mintscan.io/axelar/proposals/514), passed 6 December 2026). Holders of assets that came to Regen through Axelar have until **14 January 2027** to send them back through [app.axelar.network](https://app.axelar.network). Axelar says that once the integrations are disabled, assets left on these chains can no longer be bridged through Axelar ([Axelar's announcement](https://www.axelar.network/blog/discontinuing-23-chain-integrations)).

USDC.axl is on the marketplace allow list today, so sellers can still list credits in a currency that will soon have no route off Regen. USDC.grv has a different problem: its IBC connection to Regen has already expired, so nothing can move in or out, and no sell orders use it.

## What the proposal does

Two `MsgRemoveAllowedDenom` messages, sent by the governance module (see [proposal.json](./proposal.json)):

| Display name | Bank denom | IBC channel on Regen |
|---|---|---|
| USDC.axl | `ibc/334740505537E9894A64E8561030695016481830D7B36E6A9B6D13C608B55653` | channel-48 (client active) |
| USDC.grv | `ibc/9B1FC3F80786ACDD1808854BCFD234AFB71471C3972FF3DE0E279AFD2D50FDE4` | channel-45 (client expired) |

Card payments (`usdc`) and REGEN stay on the list and are not affected.

## What it does not do

Removing a currency from the allow list only stops new sell orders from being priced in it ([`msg_sell.go`](https://github.com/regen-network/regen-ledger/blob/v7.4.0/x/ecocredit/marketplace/keeper/msg_sell.go#L73-L81)). For sell orders that are already open (13 orders priced in USDC.axl at the time of writing, none with an expiry date):

- **They can still be bought** in USDC.axl. Buying checks only that the payment matches the order's currency, not the allow list ([`msg_buy_direct.go`](https://github.com/regen-network/regen-ledger/blob/v7.4.0/x/ecocredit/marketplace/keeper/msg_buy_direct.go#L74-L84)).
- **They can still be cancelled** by their seller ([`msg_cancel_sell_order.go`](https://github.com/regen-network/regen-ledger/blob/v7.4.0/x/ecocredit/marketplace/keeper/msg_cancel_sell_order.go#L12-L47)).
- **They can be moved to another allowed currency, but not otherwise updated.** Every update must include a price ([`msg_update_sell_orders.go`, validation](https://github.com/regen-network/regen-ledger/blob/v7.4.0/x/ecocredit/marketplace/types/v1/msg_update_sell_orders.go#L45-L48)), and a price in USDC.axl is refused ([`msg_update_sell_orders.go`, allow-list check](https://github.com/regen-network/regen-ledger/blob/v7.4.0/x/ecocredit/marketplace/keeper/msg_update_sell_orders.go#L74-L103)). So the quantity or expiry of an order that stays in USDC.axl can no longer be changed.
- **They stay open** until they sell out or are cancelled. Only expired orders are removed automatically ([`prune_sell_orders.go`](https://github.com/regen-network/regen-ledger/blob/v7.4.0/x/ecocredit/marketplace/keeper/prune_sell_orders.go#L15-L43)).

There is a precedent: proposal 24 removed eEUR in 2023, and a sell order priced in eEUR is still open today.

This means the proposal does not protect sellers on its own. A USDC.axl order left open after 14 January can still be bought by anyone holding USDC.axl on Regen, and the seller would be paid in an asset that may no longer be able to leave Regen.

## What holders and sellers should do

- If you hold USDC.axl, or any other asset that came to Regen through Axelar, send it back through [app.axelar.network](https://app.axelar.network) before 14 January 2027.
- If you have sell orders priced in USDC.axl, change their currency before then. You can update an order's price to another allowed currency (for example REGEN), or cancel it and list the credits again. Updating keeps the same order, with the credits still in escrow.

## Timing

Under this repository's guidelines, the proposal is planned to go on chain after at least one week of forum discussion: around **22 December 2026**. The 7-day vote would end before 14 January 2027, with time to resubmit once if needed.

## Next step

A separate proposal will add Injective USDC to the allow list. It will follow once a direct Regen–Injective IBC channel is running and a test transfer has confirmed the exact IBC denom.

## Verifying

- Allow list: `regen q ecocredit allowed-denoms`, or `GET /regen/ecocredit/marketplace/v1/allowed-denoms`
- Open sell orders: `GET /regen/ecocredit/marketplace/v1/sell-orders`
- Denom traces: `GET /ibc/apps/transfer/v1/denoms/{hash}`
- IBC client status: `GET /ibc/core/client/v1/client_status/{client-id}` (USDC.axl: `07-tendermint-100`; USDC.grv: `07-tendermint-97`)
