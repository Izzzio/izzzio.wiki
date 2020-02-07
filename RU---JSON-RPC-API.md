# JSON RPC API

Встроенные RPC-API методы. Доступны на RPC порту узла. При не пустом значении rpcPassword требуется HTTP Auth с указанием пароля и любого произвольного пользователя

## Основные методы



*  **GET**	/getInfo
*  **GET**	/getBlock/_:id :_
*  **GET**	/isReadyForTransaction
*  **POST**	/createWallet
*  **POST**	/resyncBlockchain
*  **GET**	/downloadWallet
*  **POST**	/restoreWallet
*  **POST**	/changeWallet

**GET**/getInfo

Получение информации о текущем узле блокчейн

**GET**/getBlock/:id :

Получение объекта блока по номеру

GET параметры:



*  **id**- Строка. Index блока

**GET** /isReadyForTransaction

Возвращает true или false. Проверка завершенности синхронизации, готовность узла создавать новые транзакции.

**POST** /createWallet

Создает новый кошелек с генерацией приватного и публичного ключа. Возвращает структуру Wallet

**POST** /resyncBlockchain

Запуск пересчёта цепочки блоков

**GET** /downloadWallet

Возвращает файл текущего кошелька с публичным и приватным ключом

**POST** /restoreWallet

Загружает структуру кошелька как основную

POST параметры:



*  **public**- Строка. Публичный ключ кошелька
*  **private**- Строка. Приватный ключ кошелька
*  **id**- Строка. Адрес кошелька
*  **block**- Число. Номер блока в котором определен кошелек
*  **balance**- Число. Баланс кошелька

**POST**	/changeWallet

Аналогично restoreWallet

POST параметры:



*  **public**- Строка. Публичный ключ кошелька
*  **private**- Строка. Приватный ключ кошелька
*  **id**- Строка. Адрес кошелька
*  **block**- Число. Номер блока в котором определен кошелек
*  **balance**- Число. Баланс кошелька

## API методы класса EcmaContract

Методы contracts/ecma предоставляют функционал работы со смарт-контрактами EcmaContract

Для взаимодействия с контрактом с помощью API используются методы:



*  **POST** /contracts/ecma/deployContract
*  **GET** /contracts/ecma/getContractInfo/_:contractAddress:_
*  **GET** /contracts/ecma/contractExists/_:contractAddress:_
*  **GET** /contracts/ecma/getContractProperty/_:contractAddress:/:property:_
*  **POST** /contracts/ecma/callMethod/_:contractAddress:/:method:_
*  **POST** /contracts/ecma/deployMethod/_:contractAddress:/:method:_
*  **POST** /contracts/ecma/deploySignedMethod/_:contractAddress:_
*  **GET** /contracts/ecma/getInfo

**POST** /contracts/ecma/deployContract

Запуск нового контракта в сеть

POST параметры:



*  **resourceRent**- Число (от 0 и более). Количество токенов выделяемых для аренды ресурсов
*  **source**- Строка. Исходный JavaScript код смарт контракта

**POST** /contracts/ecma/deployContract  _Альтернативный способ вызова_

Запуск нового контракта в сеть с помощью подписанного блока

POST параметры:



*  **resourceRent**- Число (от 0 и более). Количество токенов выделяемых для аренды ресурсов
*  **source**- JSON объект, содержащий подписанный блок запуска контракта

**GET** /contracts/ecma/getContractInfo/:contractAddress

Получение информации о контракте

GET параметры:



*  **contractAddress**- Строка. Адрес контракта

**GET** /contracts/ecma/contractExists/:contractAddress

Возвращает true - если контракт по этому адресу существует. Иначе false

GET параметры:



*  **contractAddress**- Строка. Адрес контракта

**GET** /contracts/ecma/getContractProperty/:contractAddress:/:property

Получение значения свойства контракта

GET параметры:



*  **contractAddress**- Строка. Адрес контракта
*  **property**- Строка. Название свойства

**POST** /contracts/ecma/callMethod/:contractAddress:/:method:

Вызов метода контракта, с последующим откатом изменений, и возвратом результата вызова или ошибки

GET параметры:



*  **contractAddress**- Строка. Адрес контракта
*  **method**- Строка. Название вызываемого метода

POST параметры:



*  **argsEncoded**- Строка. JSON сериализованное значение со списком аргумента вызова

**POST** /contracts/ecma/deployMethod/:contractAddress:/:method:

Вызов метода контракта, с последующей записью изменений в цепочку блоков. Возвращает содержимое нового блока или ошибку.

GET параметры:



*  **contractAddress**- Строка. Адрес контракта
*  **method**- Строка. Название вызываемого метода

POST параметры:



*   argsEncoded - Строка. JSON сериализованное значение со списком аргумента вызова

**POST** /contracts/ecma/deploySignedMethod/:contractAddress:

Вызов метода контракта, с последующей записью изменений в цепочку блоков. В отличии от deployMethod принимает на вход подписанный блок EcmaContractCallBlock

GET параметры:



*  **contractAddress**- Строка. Адрес контракта

POST параметры:



*  **source**- Строка. JSON сериализованный объект подписанного блока

**GET** /contracts/ecma/getInfo

Получение информации о последнем блоке сети
