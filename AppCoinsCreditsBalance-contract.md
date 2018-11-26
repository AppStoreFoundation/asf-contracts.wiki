### Features
<dl>
  <dt>APPC holder contract</dt>
  <dd>Contract that holds and verfies that the amount of APPC credits correlates to an amount of APPC</dd>
</dl>

### How to test
* [See how to test](https://github.com/AppStoreFoundation/asf-contracts/blob/master/README.md#how-to-test)

### How to deposit funds

####  Call the method depositFunds. You need Gas to run this command.

This method is usually called by the store. It allocates AppCoins funds that correspond to the proof of balance.This will dispatch the event Deposit.

| Name | Description |
|---|---|
| amount | Amount of APPC to be deposited in the contract |
| merkleTreeHash | Hash to verify the balance |

Events dispacthed:
- Deposit
- BalanceProof

### Withdraw funds

#### Call the method withdrawFunds. You need Gas to run this command.

This method is going to send funds back to the allowed sender address.This will dispatch the event Deposit Withdraw.

| Name | Description |
|---|---|
| amount | Amount of APPC to be withdraw |
| merkleTreeHash | Hash to verify the balance |

Events dispacthed:
- Withdraw
- BalanceProof