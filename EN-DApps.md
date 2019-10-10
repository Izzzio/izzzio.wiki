Decentralized applications in IZZZIO allow you to create additional functionality for a node. Such applications have wide functionality: 

1. Interaction with a block chain, preprocessing, reaction to chain changes 
2. Interaction with smart contracts, including the launch of new ones 
3. Interaction with other decentralized applications through built-in protocols. See StarWave, StarWaveCrypto 
4. Integrate centralized applications with decentralized.

IZZZIO uses the DApp class to write decentralized applications. The class provides all the necessary methods for working with network functionality, and ensures application compatibility with different versions of IZZZIO blockchain nodes.

# DApp
When creating a class inherited from DApp, it is recommended not to declare a constructor, and use the built-in init method instead. To process the completion state, use the terminate(cb) method.

## Globals
The following global variables are available for use in DApp:

* **global.PATH.mainDir** - path to the root directory of the IZZZIO blockchain files
* **global.PATH.configDir** - path to the configuration file directory

These variables are typically used to include module files in a project.

```javascript
const DApp = require(global.PATH.mainDir + '/app/DApp'); //DApp file included from node root

class TestDapp extends DApp {
    init(){
        console.log('DApp ready!');
    }

    terminate(cb){
        console.log('DApp terminated');
        cb();
    }

}
```
