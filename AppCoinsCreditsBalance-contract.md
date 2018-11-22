### Features
<dl>
  <dt>APPC holder contract</dt>
  <dd>Verifies that the amount of APPC credits released corresponds to an amount of APPC</dd>
</dl>

### How to test
* [See how to test](https://github.com/AppStoreFoundation/asf-contracts/blob/master/README.md#how-to-test)

### How to register proof of balance

####  Call the method registerBalanceProof. You need Gas to run this command.

This method will receive an Merkle tree root hash of address balances. This will dispatch the event BalanceProof.

| Name | Description |
|---|---|
| merkleTreeHash | The Merkle tree that will validate the amount of APPC held in the contract |

### How to deposit funds

####  Call the method depositFunds. You need Gas to run this command.

This method is usually called by the store. It allocates AppCoins funds that correspond to the proof of balance.This will dispatch the event Deposit.

| Name | Description |
|---|---|
| amount | Amount of APPC to be deposited in the contract |

### Withdraw funds

#### Call the method withdrawFunds. You need Gas to run this command.

This method is going to send funds back to the allowed sender address.This will dispatch the event Deposit Withdraw.

| Name | Description |
|---|---|
| amount | Amount of APPC to be withdraw |
