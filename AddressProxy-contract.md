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
```javascript

const AddressProxy = artifacts.require("./AddressProxy.sol");
const network = process.argv[5] || 'development';
const web3 = require('web3');

module.exports = function(callback) {
 var instance = AddressProxy.at('0xE112a13984c2eF19DBeE98E3eDa79e90DB51f0e6');
 instance.addAddress('contractName', '0x1a7a8bd9106f2b8d977e08582dc7d24c723ab0db').then(console.log)
};
```


### How to get the contract
