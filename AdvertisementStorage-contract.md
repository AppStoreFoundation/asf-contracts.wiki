### Features
<dl>
  <dt>Add a new campaign to the storage</dt>
  <dd>Create or update a campaign</dd>

  <dt>Get campaign</dt>
  <dd>Get the latest version of the campaign</dd>
</dl>

### How to test
* [See how to test](https://github.com/AppStoreFoundation/asf-contracts/blob/master/README.md#how-to-test)

### How to add a new campaign to the storage

1. Call the method setCampaign.
2. Call the method setCampaignFilters.

If you want to add another advertisement address to the Advertisement you can follow these steps:
 
1. Edit the .env file to add the new advertisement address
2. Use the the command for the following networks:  
    A. Development network  
       _npm run storage

    B. Ropsten network  
       _npm run storage:ropstem_

    C. Mainnet network  
       _npm run storage:main_

