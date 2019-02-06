### Index
* [Contract architecture](https://github.com/AppStoreFoundation/asf-contracts/wiki/Advertisement-contract#contract-architecture)
* Features
  * [Create a campaign](https://github.com/AppStoreFoundation/asf-contracts/wiki/Advertisement-contract#how-to-create-a-campaign)
  * [Register a proof of attention](https://github.com/AppStoreFoundation/asf-contracts/wiki/Advertisement-contract#how-to-register-a-proof-of-attention)
  * [Get campaign details](https://github.com/AppStoreFoundation/asf-contracts/wiki/Advertisement-contract#how-to-get-campaign-details)
  * [Cancel a campaign](https://github.com/AppStoreFoundation/asf-contracts/wiki/Advertisement-contract#how-to-cancel-a-campaign)
* [How to test](https://github.com/AppStoreFoundation/asf-contracts/wiki/Advertisement-contract#how-to-test)

### Contract Architecture

Advertisement contract is responsible for maintaining campaigns for user acquisition. 

As requirement for maintaining this contract and updating it's underlying functionalities, such as fixing a security vulnerability, Advertisement contract needs to be upgradable. Thus, Advertisement contract tries to separate contract logic from storage. To separate logic from contract storage, [Advertisement Storage](https://github.com/AppStoreFoundation/asf-contracts/wiki/AdvertisementStorage-contract) contract was created with the intent of managing every data stored and required by Advertisement contract.

Advertisement contract is also responsible for managing all AppCoins deposited by developers with intent of running user acquisition campaigns. Following the same line of thought, financial operations are also separate from Advertisement contract logic. [Advertisement Finance](https://github.com/AppStoreFoundation/asf-contracts/wiki/AdvertisementFinance-contract) contract is solely responsible for storing AppCoins deposited for user acquisition campaigns.

Both [Advertisement Storage](https://github.com/AppStoreFoundation/asf-contracts/wiki/AdvertisementStorage-contract) and [Advertisement Finance](https://github.com/AppStoreFoundation/asf-contracts/wiki/AdvertisementFinance-contract) contracts have functions, modifying contract state, restricted to Advertisement contract address, ensuring only Advertisement contract is able to issue state changes. Using the described architecture, considering an upgrade of Advertisement contract logic, it is possible to maintain user acquisition campaigns which were active before the Advertisement contract upgrade. 

### How to create a campaign

1. Call the method `createCampaign`. You need Gas and AppCoins to run this command.

To create a campaign for a certain app, a developer first need to allow the Advertisement contract to transfer the budget of the campaign to the Advertisement contract (`approve` function). After this step, calling the function `createCampaign` with following arguments:

| Name | Description |
|---|---|
| packageName  |  Package name of the app promoted in the campaign  |
| countries  | List of countries on which the campaign can be converted |
| vercodes  | List of version codes of the app allowing campaign conversion  |
| price | Amount of AppCoins the developer will be paying per installation  |
| budget | Total budget of AppCoins the developer will spend on the campaign |
| startDate | Date for the beginning of the campaign |
| endDate | Date for the termination of the campaign |

#### Country list encoding
In order to save gas, countries are passed to the `createCampaign` function, encoded as a list of three 256 bit unsigned integers. The idea behind the encoding relies on the fact that countries are encoded as 2 char country codes (ISO 3166-1 alpha-2) and this encoding can be represented in bits. So that, a campaign with country code "AA", if it existed, should have the 1st bit of the first 256 bit unsigned integer with the value of 1. A country code "AB", if it existed, should be represented in the 2nd bit of the first 256 bit unsigned integer with the value of 1.
When the country code is encoded as the 256th bit or until the 511th bit, it should be included in the second 256 bit unsigned integer. Beyond the 512th bit, the country code should be encoded in the third 256 bit unsigned integer.
The encoding algorithm is presented, in a python script, as:

```python
    codeList = ["PT","PA","FR"]
    array = ['0'] * 256 * 3
            
    for country in codeList:
        pos = (ord(country[0])-65)*26+ord(country[1])-65
        array[pos]='1'
        
    array = array[::-1]

    array_1 = ''.join(array[0:256])
    array_2 = ''.join(array[256:512])
    array_3 = ''.join(array[512:])

    print(int(array_1, 2), int(array_2, 2), int(array_3, 2))

Output:
   (0, 11418003319719161988527949411570836724227506176, 
178405961588244985132285746181186892047843328)
```   

It's worth noting that a campaign is cancelled if the developer cancels the campaign, the campaign reaches the date of campaign termination or the budget reaches a level bellow the price paid per installation. Once a campaign is created, a smart contract event named `CampaignInformation` is broadcast containing a campaign identifier (bid), the campaign owner, package name of the application, encoded country list and version codes.

### How to cancel a campaign

1. Call the method  `cancelCampaign`. You need Gas to run this command.

At any time, a developer can cancel a campaign and the remaining funds will return to his account. For that to happen the campaign owner just needs to call `cancelCampaign` with the bid of the campaign he wishes to cancel.

### How to get campaign details
To get campaign details you can call the method `getBidIdList`, retrieving the list of bids of the campaigns available.
Later it's possible to get campaign details based on a bid by calling several methods:
 - `getCampaignValidity`
 - `getPackageNameOfCampaign`
 - `getCountriesOfCampaign`
 - `getVercodesOfCampaign`
 - `getPriceOfCampaign`
 - `getStartDateOfCampaign`
 - `getEndDateOfCampaign`
 - `getBudgetOfCampaign`
 - `getOwnerOfCampaign`

### How to register a proof of attention

1. Call the method  `registerPoA`. You need Gas to run this command.

As attention is given by a user to a campaign's app, a proof-of-attention is submitted to the blockchain. If the proof-of-attention is legitimate and the user didn't submit a proof-of-attention for the same app already, he gets rewarded with AppCoins, as well as the AppStore and the OEM associated with the campaign.

A proof-of-attention is composed by a pair (timestamp, nonce). The timestamp is given by the AppCoins SDK when a proof-of-attention nonce is calculated. Each timestamp should also be spaced 10 seconds from each other until 12 (timestamp, nonce) are calculated. A nonce is a number calculated so that the sha256 of the proof-of-attention submission begins with a predetermined number of zeros (currently 4). The algorithm used for nonce verification:

```python 
byteArray = packageName
for timestamp in timestampList:
   byteArray += timestamp

firstHash = sha256(byteArray)

byteArray2 = [] 
for nonce in nonceList:
   byteArray2 += nonce
byteArray2 += firstHash

finalHash = sha256(byteArray2)

if finalHash starts with 4 leading zeros:
  return valid
else:
  return invalid
```
**Currently the nonces of a Proof-of-attention for advertisement contract are not verified by the contract.**
A proof-of-attention is submited to the blockchain though registerPoA function of the Advertisement contract, following the flow represented on the diagram:

![AsIs](https://raw.githubusercontent.com/wiki/AppStoreFoundation/asf-contracts/imgs/RegisterPoAAsIs.png) 

Once a proof-of-attention is successfully submitted, a `PoARegistered` event is broadcast in the blockchain, containing the bid id of the campaign, the package name, timestamp list and nonce list (as part of the proof-of-attention), wallet name which submitted the proof and the country code from which the proof was submitted.
### How to test
* [See how to test](https://github.com/AppStoreFoundation/asf-contracts/blob/master/README.md#how-to-test)