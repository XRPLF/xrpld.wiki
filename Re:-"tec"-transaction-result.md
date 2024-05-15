## Under what circumstances would an `EscrowCreate` transaction fail with a `tecNO_PERMISSION` code?

- It's usually because of time
- [example transaction](https://testnet.xrpl.org/transactions/480BE7E1A2A2ADD5161D665D2FD7B420FB84A3C621046D0F0FFB4EA4CEA0F1BF/simple)
- https://github.com/XRPLF/rippled/blob/0ce15e0e358996b5371d2adc83e911cc7a3a7225/src/ripple/app/tx/impl/Escrow.cpp#L169-L195
- If the transaction specifies a `CancelAfter` or `FinishAfter` and the ledger is already past that time, then it fails with `tecNO_PERMISSION`

## What is Path Dry error?

`tecPATH_DRY` (path dry) means the transaction failed because the provided [paths](https://xrpl.org/docs/concepts/tokens/fungible-tokens/paths/) did not have enough liquidity. This could mean that the source and destination accounts are not linked by [trust lines](https://xrpl.org/docs/concepts/tokens/fungible-tokens/). In other words, the customer doesn't have the necessary trust line set up, or your issuer's rippling settings aren't configured correctly.

The path dry error may occur in one of the following scenarios:

1. When you are trying to send a payment in a currency you presently do not own and there is not enough liquidity on the markets to execute a conversion.
- Solution: Manually exchange funds to the destination currency.

2. When the destination address does not have the correct trust line.
- Solution: Send another currency or enable the correct trust line at the destination address.

For more information, see: https://support.xumm.app/hc/en-us/articles/4405655710482-Trustline-Troubleshooting-tecPATH-DRY-