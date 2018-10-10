### Index
* [Contract architecture](https://github.com/AppStoreFoundation/asf-contracts/wiki/Extended-Advertisement-contract#contract-architecture)
* Features
  * [Create a campaign](https://github.com/AppStoreFoundation/asf-contracts/wiki/Advertisement-contract#how-to-create-a-campaign)
  * [Register a proof of attention](https://github.com/AppStoreFoundation/asf-contracts/wiki/Advertisement-contract#how-to-register-a-proof-of-attention)
  * [Get campaign details](https://github.com/AppStoreFoundation/asf-contracts/wiki/Advertisement-contract#how-to-get-campaign-details)
  * [Cancel a campaign](https://github.com/AppStoreFoundation/asf-contracts/wiki/Advertisement-contract#how-to-cancel-a-campaign)
* [How to test](https://github.com/AppStoreFoundation/asf-contracts/wiki/Advertisement-contract#how-to-test)

### Contract Architecture

Extended Advertisement contract is responsible for maintaining campaigns for user acquisition using an [extension of the AppCoins protocol](https://github.com/AppStoreFoundation/docs/wiki/User-Acquisition:-UA-Extended).
As with [Advertisement contract](https://github.com/AppStoreFoundation/asf-contracts/wiki/Advertisement-contract), 
Extended Advertisement contract is upgradable. Thus, Extended Advertisement contract retains the contract's logic and [Extended Advertisement Storage contract](https://github.com/AppStoreFoundation/asf-contracts/wiki/Extended-Advertisement-Storage-contract) handles and stores every information required by the Extended Advertisement contract.

Extended Advertisement contract remains responsible for managing all AppCoins deposited by developers with intent of running extended user acquisition campaigns. As of this fact, [Extended Advertisement Finance](https://github.com/AppStoreFoundation/asf-contracts/wiki/Extended-Advertisement-Finance-contract) contract is responsible for storing AppCoins for that purpose.

As Advertisement Storage and Advertisement Finance contracts, both [Extended Advertisement Storage](https://github.com/AppStoreFoundation/asf-contracts/wiki/Extended-Advertisement-Storage-contract) and [Extended Advertisement Finance](https://github.com/AppStoreFoundation/asf-contracts/wiki/Extended-Advertisement-Finance-contract) require that only the Extended Advertisement contract is able to make function calls modifying contract's state.
