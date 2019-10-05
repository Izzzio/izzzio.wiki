# IZZZIO Blockchain configuration
The platform provides users with a a lot of customizable features. The configuration of the node is described in the config.json file in current dir. You can also specify a different configuration file path with the `--config` argument.

The configuration file is presented in JSON format.



## Description of possible configuration file parameters
For version 1.1.5

``` httpPort: 3001,                 //RPC/API port. (Also port for 'frontend' directory)

p2pPort: 6013,                      //p2p connection port

httpServer: 'localhost',            //RPC/API binding address

rpcPassword: '',                    //RPC/API connection password (HTTP Basic Auth)

initialPeers: []                    //List of initial nodes address

allowMultipleConnectionsFromIp: true,//Allow multiple p2p connections from a single address. Recommended values: False - if the network has a lot of loops, True - if a proxy server is used for the connection

maxPeers: 80,                       //Max p2p connections

upnp: {                             //Configuring automatic host lookups using a DNS query

    enabled: true,                      //Enable lookup

    token: 'iz3node'                    //Search token. Shoud be same in whole network

}

networkPassword: '',                //Network password. Used to create private networks.

blockAcceptCount: 20,               //Number of Transaction Confirmation Blocks (LC Mechanism)

hearbeatInterval: 10000,            //Node internal timer. It affects the speed of repeated attempts to connect, save states to disk, etc. (msec)

peerExchangeInterval: 5000,         //Peer List Exchange Frequency (msec)

maxBlockSend: 600,                  //The maximum number of blocks to send. Must be bigger than blockQualityCheck (LC Mechanism)

blockQualityCheck: 100,             //Number of over blocks that are requested to verify chain validity (LC Mechanism)

limitedConfidenceBlockZone: 288,    //Confidence zone (LC Mechanism). The chain cannot be changed before this zone. Must be bigger than blockQualityCheck

generateEmptyBlockDelay: 300 * 1000,//The frequency of creating empty blocks when no blocks are created in the network. false - to disable

blockHashFilter: {                   //LCPoA hash validity filter

    blockEndls: []                   //4 characters at the end of the block hash. This must have a hash matching the Genesis Block

}

genesisTiemstamp: 1492004951 * 1000, //Genesis block timestamp (msec)

lcpoaVariantTime: 1,                //The number of milliseconds required to generate one block hash (LCPoA)

validators: []                      //Additional consensus plugins. IMPORTANT: Consensus plug-ins proceeds blocks in the same order in which they are specified in this parameter.

emptyBlockInterval: 10000,          //Interval for checking whether to create empty block

maxTransactionAtempts: 5,           //Сколько попыток добавить блок предпренимается до решения отмены добавления блока в сеть

checkExternalConnectionData: false, //Проверять внешние данные на соответствие (конфигурации других узлов)

enableMessaging: false,             //Разрешить использование шины сообщений (необходима для некоторых консенсусов)

recieverAddress: '123',             //Внутресетевой адрес узла сети. Используется в шине сообщений, а также протоколе StarWave

messagingMaxTTL: 3,                 //Максимальный предел скачков сообщения

maximumInputSize: 2 * 1024 * 1024,  //Максимальный объем обрабатываемых данных от внешних узлов. Рекомендуется не больше 15 мб

allowMultipleSocketsOnBus: false,   //Разрешить на подключение сокетов с разными адресами на один адрес узла

walletFile: './wallet.json',        //Адрес файла кошелька

workDir: '.',                       //Рабочая директория

blocksDB: 'blocks',                 //Как хранить БД блоков: false - для хранения в ОЗУ, mem://blocks.json для хранения в ОЗУ и записи на ПЗУ при выгрузке. Строка, для хранения на диске.

blocksSavingInterval: 300000,       //Интервал сохранения блоков. false = для отключения автосохранения, или количество милилсекунд

appEntry: false,                    //Точка входа в "приложение" DApp. False - если не требуется

startMessage: false,                //Сообщение, которое выводится при запуске узла

ecmaContract: {                     //Конфигурация смарт контрактов EcmaContracts

     enabled: true,                          //Система обработки контрактов включена

     allowDebugMessages: false,              //Разрешает вывод сообщений смарт контрактам (используется для отладки)

     contractInstanceCacheLifetime: 10000,   //Время жизни экземпляра виртуальной машины контракта
}

masterContract: 5                       //Главный контракт в системе. Должен поддерживать методы управления ресурсами

hashFunction: 'SHA256',                 //Функция, используемая для вычисления хэша. Регистрируется плагинами

signFunction: '',                       //Функция вычисления цифровой подписи и генерации паролей(пусто-по умолчанию), варианты: 'GOST' 'GOST256' 'NEWRSA'

keyLength: 2048,                        //Длина ключа (передается в некоторые из плагинов)

plugins: []                             //Массив со списком загружаемых плагинов (кроме плагинов консенсусов)
```

Пример реального конфигурационного файла можно найти в репозитории конфигурации BigNet: [https://github.com/Izzzio/izzzio/blob/master/BigNet/config.json](https://github.com/Izzzio/izzzio/blob/master/BigNet/config.json)

