# Node.js API
Node.js биндинги API. Доступны в главном репозитории в /api/node/

## Класс NodeRPC


Конструктор:

**new NodeRPC**([_RPCUrl = 'http://localhost:3001/', pass = ''_])

Агрументы:

* **RPCUrl** (string) - Адрес удаленного сервера, к которому происходит подключение в формате “http://address:port”
* **pass** (string) - Пароль для подключения к удаленному серверу
**Returns object:**

	Проинициализированный объект с набором методов.

Http запрос к серверу:

**_urlRequest**([_method = 'GET', url = "", params = [], password = '', login = "1337"_])

Аргументы:

* **method** (string) - Метод выполнения запроса
* **url** (string) - Адрес к которому выполняется запрос
* **params** (array) - Массив параметров запроса (для POST)
* **password** (string) - Пароль(в случае, если подключение защищено паролем)
* **login** (string) - Логин для подключения
**Returns** Promise<object>:

	Возвращает промис объекта ответа сервера на запрос

RPC запрос к серверу:

**_request**([_method = "", params = [], paramStr = ''_])

Аргументы:

* **method** (string) - Метод, вызываемый на сервере
* **params** (array) - Массив параметров запроса (для POST)
* **paramStr** (string) - Параметры, которые будут добавлены в URL запроса
**Returns** Promise<object>:

	Возвращает промис объекта с содержимым поля данных ответа от сервера

Получение информации и статуса блокчейна:

**getInfo**()

**Returns** Promise<object>:

	Возвращает промис c информацией о блокчейне

Создание и регистрация нового кошелька:

**createWallet**()

**Returns** Promise<object>:

	Возвращает промис с информацией о новом кошельке

Получение адреса текущего кошелька:

**getWallet**()

**Returns** Promise<string>:

	Возвращает промис с адресом текущего кошелька

Изменение текущего кошелька на новый. Список транзакций при этом будет пересчитан, что может занять значительное время:

**changeWalletByData**(id, privateKey, publicKey)

Аргументы:

* **id** (string) - Адрес нового кошелька
* **privateKey** (string) - Приватный ключ для нового кошелька
* **publicKey** (string) - Публичный ключ для нового кошелька
**Returns** Promise<string>:

	Возвращает промис со статусом выполнения операции

Получение блока по его id: 

**getBlockById**(blockId)

Аргументы:

* **blockId** (number | string) - Идентификатор блока
**Returns** Promise<object>:

	Возвращает промис с информацией о блоке

## Класс EcmaSmartRPC

Данный класс предоставляет основной набор методов для работы с ECMA контрактами. Унаследован от NodeRPC. 

Конструктор:

**new EcmaSmartRPC**([_RPCUrl = 'http://localhost:3001/', pass = ''_])

Агрументы:

* **RPCUrl** (string) - Адрес удаленного сервера, к которому происходит подключение в формате “http://address:port”
* **pass** (string) - Пароль для подключения к удаленному серверу
Returns object:
	Проинициализированный объект с набором методов.

Получение информации о подсистеме смарт контрактов ECMA.

**ecmaGetInfo**()

Returns Promise<object>:
	Возвращает промис объекта с информацией о подсистеме смарт контрактов ECMA.

Получение информации о контракте:

**ecmaGetContractInfo**(contractAddress)

Аргументы:

* **contractAddress** (string) - Адрес контракта, информацию о котором хотим получить
Returns Promise<object>:
	Возвращает промис объекта с информацией о контракте.

Получение свойства контракта:

**ecmaGetContractProperty**(contractAddress, property)

Аргументы:

* **contractAddress** (string) - Адрес контракта, информацию о котором хотим получить
* **property** (string) - Имя свойства
Returns Promise<any>:
	Возвращает промис с запрашиваемым свойствам. Тип возвращаемого значения зависит от типа свойства.

Вызов метода контракта, с последующим откатом изменений:

**ecmaCallMethod**(contractAddress, method, params) 

Аргументы:

* **contractAddress** (string) - Адрес контракта
* **method** (string) - Имя вызываемого метода
* **params** (array) - Параметры для метода
Returns Promise<any>:
	Возвращает промис результата вызова или ошибку.

Вызов метода контракта, с последующей записью изменений в цепочку блоков:

**ecmaDeployMethod**(contractAddress, method, params) 

Аргументы:

* **contractAddress** (string) - Адрес контракта
* **method** (string) - Имя вызываемого метода
* **params** (array) - Параметры для метода
Returns Promise<any>:
	Возвращает промис с содержимым блока или ошибку.

Запуск нового контракта в сеть:

**ecmaDeployContract**(source [, _resourceRent = '0'_])

Аргументы:

* **source**(string) - Исходный JavaScript код смарт контракта
* **resourceRent**(string | number) - Количество токенов выделяемых для аренды ресурсов 
Returns Promise<any>:
	Возвращается объект контракта либо ошибка
	
Запуск нового контракта в сеть с подписанным блоком:

**ecmaDeployContractSignedBlock**(block [, _resourceRent = '0'_])

Аргументы:

* **block** (object) - JavaScript объект подписанного блока контракта
* **resourceRent** (string | number) - Количество токенов выделяемых для аренды ресурсов 
Returns Promise<any>:
	Возвращается объект контракта либо ошибка

Вызов метода контракта, с последующей записью изменений в цепочку блоков. В отличии от deployMethod принимает на вход подписанный блок EcmaContractCallBlock:

**ecmaDeployMethodSignedBLock**(contractAddress, block)

Аргументы:

* **contractAddress** (string) - Адрес контракта
* **block** (object) - JavaScript объект подписанного блока контракта
Returns Promise<any>:
	Возвращает промис с содержимым блока или ошибку.
