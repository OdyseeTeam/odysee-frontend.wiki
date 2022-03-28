Sending Fiat Tips is enabled via our payment processor.

The relevant code is in the `handleSubmit` function which makes the call to `doSendCashTip` at `ui/component/walletSendTip/view.jsx:195`

This ends up making the call in `wallet.js` at `ui/redux/actions/wallet.js:718`

Currently, a creator must have a bank account added to be able to receive cash tips. A viewer must also have a card connection to be able to give a tip.

To add a bank account to receive tips you can do so at 

Two checks are done while giving a tip to make sure that a card and a bank account are both present, at:

`ui/component/walletTipAmountSelector/view.jsx:118` (checks customer's card)
`ui/component/walletTipAmountSelector/view.jsx:140` (checks creator's bank account)
