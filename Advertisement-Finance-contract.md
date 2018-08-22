### Features
* [Set Advertisement Storage contract address](https://github.com/AppStoreFoundation/asf-contracts/wiki/Advertisement-Finance-contract#set-advertisement-storage-contract-address)
* [Set main Advertisement contract address](https://github.com/AppStoreFoundation/asf-contracts/wiki/Advertisement-Finance-contract#set-main-advertisement-contract-address)
* [Increase developer's balance](https://github.com/AppStoreFoundation/asf-contracts/wiki/Advertisement-Finance-contract#increase-developers-balance)
* [Pay to specific address](https://github.com/AppStoreFoundation/asf-contracts/wiki/Advertisement-Finance-contract#pay-to-specific-address)
* [Withdraw](https://github.com/AppStoreFoundation/asf-contracts/wiki/Advertisement-Finance-contract#withdraw) 
* [Reset contract](https://github.com/AppStoreFoundation/asf-contracts/wiki/Advertisement-Finance-contract#reset-contract)

### Functionality
Advertisement Finance contract is part of Advertisement contract, as explain in the Contract Architecture section of Advertisement contract. Most of the operations available in this contract are performed by a defined authorised address which will be the Advertisement contract in most cases, although some operations can also be performed by the Advertisement Finance contract owner. 

Advertisement Finance contract main function is to work as an upgradable deposit of funds to be used by Advertisement's main contract. Thus, **Advertisement contract is responsible for transferring the respective Appcoins to this contract before updating the balance of a developer in Advertisement Finance contract**.

### Set Advertisement Storage contract address
As a fail-safe mechanism for contract upgrades, Advertisement Storage contract address must be registered to Advertisement Finance contract. This mechanism enables Fincance contract to check that a newer Advertisement contract is using the same Storage contract as earlier defined. Thus, trying to ensure the balance of Advertisement Finance contract remains consistent with the campaigns stored in Advertisement Storage contract.

To set an Advertisement Storage contract, it is required to call `setAdsStorageAddress` function on Advertisement Finance contract, with the correct Advertisement Storage contract address. **This function can only be performed by the contract owner or by the main Advertisement Contract. This function also resets Advertisement Finance contract, thus returns remaining funds on Advertisment Finance contract to its owners.**

### Set main Advertisement contract address

When it is necessary to upgrade Advertisement contract, the contract owner just needs to be sure the new Advertisement contract implements `getAdvertisementStorageAddress` function. This function will return the Advertisement Storage contract address in use by the new Advertisement contract and **is mandatory for the upgrade to work**.

After the new Advertisement contract is deployed, the Advertisement Finance contract owner just needs to call `setAdsContractAddress` function on Advertisement Finance contract, with the new Advertisement contract address. This function will verify if the new Advertisement contract is using the same Advertisement Storage contract address earlier registered on the Advertisement Finance contract. **In case of Advertisement Storage address mismatch this function will be reverted and the upgrade will not be made.**


### Increase developer's balance

### Pay to specific address

### Withdraw 

### Reset contract

