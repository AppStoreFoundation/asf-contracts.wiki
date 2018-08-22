### Features
<dl>
  <dt>Make in-app purchases</dt>
  <dd>Purchase in-app items</dd>
</dl>

### How to test
* [See how to test](https://github.com/AppStoreFoundation/asf-contracts/blob/master/README.md#how-to-test)

### How to make in-app purchases

1. Call the method buy. You need Gas to run this command.

This method is usually called using the Android wallet. Once an application integrates the In-app Billing functionality of AppCoins Protocol, an in-app item purchase can be processed using AppCoins. When this happens, the AppCoins Android SDK will communicate with the Android wallet which later submits a buy call to the IAB contract with the following arguments:

| Name | Description |
|---|---|
| sku | item id |
| packagename | Campaign's package name |
| amount | value in AppCoins of the item bought |
| appCAddr | AppCoins contract address  |
| dev | developer's wallet address |
| appstore | appstore's wallet address |
| oem | oem's wallet address |
| countryCode | country code (hexa) |
