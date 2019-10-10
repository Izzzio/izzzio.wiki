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

## Recommendations
These recommendations will avoid most of the mistakes in designing and writing a contract. **Remember that a running contract cannot be modified or updated in the future!**

* To implement a token, use the TokenRegister data type or inherit a contract from TokenContract
* To work with numbers (like balances) use the BigNumber class
* It is recommended to inherit any contract from the Contract class, which implements the basic data protection and processing systems for contracts
* Check all input data for types, as well as mandatory data conversion to the desired type
* Perform contract execution environment checks using assert and others
* Important data, such as the address of the contract holder, should be determined in advance in a constant before the contract class
* Remember that the data recorded on the blockchain is open and accessible to everyone.

## Optimization
* Minimize reading and writing data to stored objects KeyValue, TypedKeyValue, BlockchainArray, BlockchainMap
* Minimize or not use loops with iteration of an indefinite or very large number of elements

## Creating simple token

The IZZZIO blockchain uses its own standard for describing token contracts, similar to the ERC20 standard of the Ethereum blockchain, but with some differences. The IZ3 Token standard (IZ3T) requires certain methods and properties implemented in the contract. Most of these methods are already implemented in the built-in TokenContract class, from which it is recommended to inherit any token contract.

An example of a simple token that complies with the IZ3T standard and security recommendations:

```
//Определение размера эмиссии
const EMISSION = 10000;

//Определение адреса владельца контракта
const CONTRACT_OWNER = 'SOME_ADDR';

class TestToken extends TokenContract{

    //Инициализация токена. Обратите внимание, что init используется в качестве конструктора
    init() {
        super.init(EMISSION);
    }

    //Свойство данных о контракте
    get contract() {
        return {
            name: 'Token name',
            ticker: 'TokenTicker',
            owner: CONTRACT_OWNER,
            emission: EMISSION,
            type: 'token',
        };
    }
}

//Передача класса контракта в управление виртуальной машине
global.registerContract(TestToken);
```