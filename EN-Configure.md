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

maxPeers: 80,                       //Максимальное количество p2p подключений

upnp: {                             //Конфигурация автоматического поиска узлов с помощью DNS запроса

    enabled: true,                      //Включить автоматическое обнаружение узлов в сети

    token: 'iz3node'                    //Токен по которому узел будет искать другие узлы

}

networkPassword: '',                //"пароль" доступа к сети. Используется для создания приватных сетей

blockAcceptCount: 20,               //Количеств блоков подтверждения транзакции (LC)

hearbeatInterval: 10000,            //Внутренний таймер узла. Влияет на скорость повторных попыток подключений, сохранения состояний на диск и т.д.

peerExchangeInterval: 5000,         //Частота обмена списками пиров

maxBlockSend: 600,                  //Максимальное количество отправляемых блоков. Должно быть больше blockQualityCheck (LC)

blockQualityCheck: 100,             //Количество блоков "сверх", которые запрашиваются для проверки валидности цепочки (LC)

limitedConfidenceBlockZone: 288,    //Зона "доверия" (LC). Цепочку ранее этой зоны менять нельзя. Должно быть больше blockQualityCheck

generateEmptyBlockDelay: 300 * 1000,//Частота создания пустых блоков при простое сети. false - для отключения

blockHashFilter: {                   //Фильтр корректных блоков для LCPoA

    blockEndls: []                   //4 символа в коце блока. Сюда должен попасть совпадающий с Genesis Block хеш

}

genesisTiemstamp: 1492004951 * 1000, //Таймстамп 0 блока сети в миллисекундах

lcpoaVariantTime: 1,                //Количество милилсекунд, требуемое на генерацию одного хеша блока (LCPoA)

validators: []                      //Плагины дополнительных консенсусов. ВАЖНО: Передача блоков плагинам консенсусов идёт в том-же порядке, в котором они указаны в этом параметре.

emptyBlockInterval: 10000,          //Интервал проверки необходимости выпуска пустого блока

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

