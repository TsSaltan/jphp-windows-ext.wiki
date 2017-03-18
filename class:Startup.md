# Startup
* **namespace** [`bundle\windows`](bundle/windows)

Класс содержит функции для работы с автозапуском 

---

* **Статичные методы** 

  * `Startup :: `[`getList()`](#getlist) - Получить список программ, находящихся в автозагрузке 
  * `Startup :: `[`add()`](#add) - Добавляет программу в автозагрузку 
  * `Startup :: `[`find()`](#find) - Найти запись в автозапуске по исполняемому файлу 
  * `Startup :: `[`isExists()`](#isexists) - Находится ли данный файл в автозапуске 
  * `Startup :: `[`getUserStartupDirectory()`](#getuserstartupdirectory) - Возвращает путь к пользовательской папке автозагрузки 
  * `Startup :: `[`getCommonStartupDirectory()`](#getcommonstartupdirectory) - Возвращает путь к папке автозагрузки для программ 




## Статичные методы
      
### `getList()`
```php
Startup::getList() : array 
```
Получить список программ, находящихся в автозагрузке 



**Возвращаемые значения:** 
`array` - массив экземпляров класса [`startupItem`](../wiki/class:result\startupItem) 


---
      
### `add()`
```php
Startup::add(string $file, string $description = null) : \result\startupItem 
```
Добавляет программу в автозагрузку 

**Список параметров:**
 * **string** `$file` - Команда для запуска 
 * **string** `$description = null` - Описание 


**Возвращаемые значения:** 
[`startupItem`](../wiki/class:result\startupItem) 


---
      
### `find()`
```php
Startup::find(string $file) : \result\startupItem | false 
```
Найти запись в автозапуске по исполняемому файлу 

**Список параметров:**
 * **string** `$file` - Путь к исполняемому файлу 


**Возвращаемые значения:** 
[`startupItem`](../wiki/class:result\startupItem) | false - в случае ошибки возвращает false 


---
      
### `isExists()`
```php
Startup::isExists(string $file) : bool 
```
Находится ли данный файл в автозапуске 

**Список параметров:**
 * **string** `$file` - Путь к исполняемому файлу 


**Возвращаемые значения:** 
`bool` 


---
      
### `getUserStartupDirectory()`
```php
Startup::getUserStartupDirectory() : string 
```
Возвращает путь к пользовательской папке автозагрузки 



**Возвращаемые значения:** 
`string` 


---
      
### `getCommonStartupDirectory()`
```php
Startup::getCommonStartupDirectory() : string 
```
Возвращает путь к папке автозагрузки для программ 



**Возвращаемые значения:** 
`string` 


---
  

