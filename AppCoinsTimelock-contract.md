### Features
<dl>
  <dt>Token holder contract</dt>
  <dd>That will allow a beneficiary to extract the tokens after a given time</dd>
</dl>

### How to test
* [See how to test](https://github.com/AppStoreFoundation/asf-contracts/blob/master/README.md#how-to-test)

### How to Allocate funds

1.a. Call the method allocateFunds. You need Gas to run this command.

This method is usually called by the store. It allocates AppCoins funds of an address until the release time expires.

| Name | Description |
|---|---|
| address | address of the user that will have its funds allocated   |
| amount | amount to be allocated |

1.b. Call the method allocateFundsBulk. You need Gas to run this command.

This method is usually called by the store. It allocates AppCoins funds of multiple addresses until the release time expires.

| Name | Description |
|---|---|
| addresses | array of addresses that will have its funds allocated   |
| amounts | array of amounta to be allocated |

### How to Allocate funds

1.a. Call the method allocateFunds. You need Gas to run this command.

This method is usually called by the store. It allocates AppCoins funds of an address until the release time expires.

| Name | Description |
|---|---|
| address | address of the user that will have its funds allocated   |
| amount | amount to be allocated |
