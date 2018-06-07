### Features
<dl>
  <dt>Add a new contract address</dt>
  <dd>Create or update a contract address.</dd>

  <dt>Get contract address</dt>
  <dd>Get the latest contract address.</dd>
</dl>

### How to test
* [See how to test](https://github.com/AppStoreFoundation/asf-contracts/blob/master/README.md#how-to-test)

### How to add a new contract address using truffle

1. Initiate the AddressPorxy
2. Call the method addAddress.

```javascript

const AddressProxy = artifacts.require("./AddressProxy.sol");
const web3 = require('web3');

module.exports = function(callback) {
 var instance = AddressProxy.at('0xE112a13984c2eF19DBeE98E3eDa79e90DB51f0e6');
 instance.addAddress('appcoins', '0x1a7a8bd9106f2b8d977e08582dc7d24c723ab0db').then(console.log)
};
```

If you want to change the main addresses (AppCoins, Advertisemtn, Abi) at the same time, you can follow these steps:
1. copy the file .env.example to .env
```sb
$  cd /path/of/the/project
$  cd deploy
$  cp .env.example .env
```
2. Edit the .env file
3. Use the the command for the following networks:  
    A. Development network  
       _npm run address_

    B. Ropsten network  
       _npm run address:ropstem_

    C. Mainnet network  
       _npm run address:main_


### How to get the contract address


1. Initiate the [Web3](https://github.com/ethereum/web3.js/)
2. Initiate the AddressProxy
3. Call the method getAddreddById


```javascript

if (typeof web3 !== 'undefined') {
  // Use Mist/MetaMask's provider
  window.web3 = new Web3(web3.currentProvider);
} else {
  const infuraKey = 'your infura key...';
  window.web3 = new Web3(new Web3.providers.HttpProvider(https://mainnet.infura.io/infuraKey));
}

const addressProxyAbi = ['AddressProxyAbi...'];
const addressProxyAddress = '0xE112a13984c2eF19DBeE98E3eDa79e90DB51f0e6';

const contractAddressProxy = new web3.eth.Contract(addressProxyAbi, addressProxyAddress);

contractAddressProxy.methods.getContractAddressById(web3.utils.fromAscii('appcoins')).call(function(err, address) {
                if(!err) {
                    resolve(address);
                } else {
                    reject();
                }
            })


```

### Available contracts
As of today the available contracts are:

1. mainnet
  1.1. advertisement
  1.2. appcoins
  1.3. appcoinsiab

2. ropsten
  2.1. advertisement
  2.2. appcoins
  2.3. appcoinsiab


