### Features
<dl>
  <dt>Add a new campaign to the storage</dt>
  <dd>Create or update a campaign</dd>

  <dt>Get campaign</dt>
  <dd>Get the campaign by id</dd>
</dl>

### Functionality 

Advertisement Storage contract is part of Advertisement contract, as explain in the contract Architecture of Advertisement contract. All operations with intent to change internal contract state are restricted to a list of authorized addresses which usually includes the main Advertisement contract and the Advertisement Storage contract's owner.

Advertisement Storage contract stores every campaign registered for user acquisition by its developer. A campaign is registered in the Storage contract with the following information, bidId (which uniquely identifies the campaign), price which the campaign owner is willing to pay for each app instalation, the start and end dates of the campaign and finally the owner of the campaign. An additional field is registered for each campaign detailing if a campaign is still valid.

### How to test
* [See how to test](https://github.com/AppStoreFoundation/asf-contracts/blob/master/README.md#how-to-test)

### How to add a new campaign to the storage

1. Call the method setCampaign.
2. Call the method setCampaignFilters.

If you want to add another advertisement address to the Advertisement you can follow these steps:
 
1. Edit the .env file to add the new advertisement address
2. Use the the command for the following networks:  
    A. Development network  
       _npm run storage_

    B. Ropsten network  
       _npm run storage:ropstem_

    C. Mainnet network  
       _npm run storage:main_

