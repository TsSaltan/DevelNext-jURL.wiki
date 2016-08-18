## DevelNext jURL Module
Модуль для работы с сетью c поддержкой curl_* функций

### Возможности
- Работа с куками
- Работа с прокси
- Отправка POST, PUT, DELETE запросов
- Загрузка файлов
- Изменение User-Agent, Referer
- Поддержка Basic авторизации ([пример](http://test.tssaltan.ru/curl/basic.php))
- Отображение ошибок и характеристик соединения

### Changelog
````
--- 0.4 ---
[Fix] Компилируются в байт-код все компоненты модуля
[Fix] Исправление ошибок

--- 0.3.1 ---
[Add] Добавлены подсказки
[Fix] Исправлен баг, из-за которого прогресс загрузки мог не дойти до 100%

--- 0.3 ---
[Add] Добавлены параметры CURLOPT_POST, CURLOPT_GET, CURLOPT_PUT, CURLOPT_INFILE
```

### Menu
* [Поддерживаемые функции curl_*](https://github.com/TsSaltan/DevelNext-jURL/wiki/%5BcURL%5D-%D0%A4%D1%83%D0%BD%D0%BA%D1%86%D0%B8%D0%B8-curl_*)
* [Поддерживаемые параметры CURLOPT_*](https://github.com/TsSaltan/DevelNext-jURL/wiki/%5BcURL%5D-%D0%9F%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D1%8B-CURLOPT_*)
* [Методы класса jURL](https://github.com/TsSaltan/DevelNext-jURL/wiki/%5BjURL%5D-Методы)
* [Примеры](https://github.com/TsSaltan/DevelNext-jURL/wiki/%D0%9F%D1%80%D0%B8%D0%BC%D0%B5%D1%80%D1%8B)
* [Форум](http://community.develstudio.org/showthread.php/13145-cURL-в-DevelNext)