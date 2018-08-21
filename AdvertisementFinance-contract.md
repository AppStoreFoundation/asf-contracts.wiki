### Features
* Set the Advertisement Storage contract address
* Set the main Advertisement contract address
* Increase developer's balance
* Pay to specific address
* Withdraw a certain amount back to a developer's address
* Reset contract

### Functionality
Advertisement Finance contract is part of Advertisement contract, as explain in the Contract Architecture section of Advertisement contract. Most of the operations available in this contract are performed by a defined authorised address which will be the Advertisement contract in most cases, although some operations can also be performed by the Advertisement Finance contract owner. 

Advertisement Finance contract main function is to work as an upgradable deposit of funds to be used by Advertisement's main contract. Thus, **Advertisement contract is responsible for transferring the respective Appcoins to this contract before updating the balance of a developer in Advertisement Finance contract**.


