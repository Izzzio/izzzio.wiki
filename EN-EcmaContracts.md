EcmaContracts implements a smart contract management and execution environment. EcmaContracts monitors the state of running virtual machine instances, resource consumption, and provides contract execution environments with methods and objects necessary for working. Interaction with such objects allows you to create powerful and functional decentralized systems.

EcmaContracts based on [isolated-vm](https://github.com/laverdet/isolated-vm) module that uses Chrome's V8 JavaScript engine (same as Node.js).

Also EcmaContracts supports plugins for improve smart-contracts. For example, this allows you to add support for additional cryptographic functions to smart contracts or add support for other programming languages using an external virtual machines or environments.

## Additional about EcmaContracts 

### Mocks and supports
* Replaced method Math.random (). Added support for external seed form blockchain state
* Date mocked and freezed to support state persistence

## Smart contracts writing rules
* Use synchronous JS style. **Async is not supported**.
* The names of all private methods and properties must starts with the “_” character to prevent external access to them
* Do not use a standard class constructor. To initialize a class, you must use the **init** and **deploy** method to handle the first run.
* To save data between instances, you need to use the saved objects KeyValue, TypedKeyValue, BlockchainArray, BlockchainMap
