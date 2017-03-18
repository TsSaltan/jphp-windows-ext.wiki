# startupItem
* **namespace** [`bundle\windows\result`](bundle/windows/result)
* **parent** [`bundle\windows\result\abstractItem`](../wiki/class:result\abstractItem)

---

* **Методы**
  * `->`[`__construct()`](#__construct) 
  * `->`[`delete()`](#delete) - Удалить объект из автозагрузки 
  * `->`[`getTitle()`](#gettitle) - Заголовок 
  * `->`[`getCommand()`](#getcommand) - Команда для запуска 
  * `->`[`getFile()`](#getfile) - Путь к исполняемому файлу 
  * `->`[`getShortcut()`](#getshortcut) - Расположение ярлыка для запуска 
  * `->`[`getLocation()`](#getlocation) - Расположение записи для запуска 


* **Свойства**

  * `->`[`title`](#title) - Заголовок 
  * `->`[`command`](#command) - Команда для запуска 
  * `->`[`file`](#file) - Путь к файлу 
  * `->`[`shortcut`](#shortcut) - Путь к ярлыку 
  * `->`[`location`](#location) - Расположение записи (Реестр, папка startup и т.д.) 


## Свойства
    
### `title`

> **Данное свойство доступно только для чтения!**

Заголовок 

**Тип:** `string` 

---
      
### `command`

> **Данное свойство доступно только для чтения!**

Команда для запуска 

**Тип:** `string` 

---
      
### `file`

> **Данное свойство доступно только для чтения!**

Путь к файлу 

**Тип:** `string` 

---
      
### `shortcut`

> **Данное свойство доступно только для чтения!**

Путь к ярлыку 

**Тип:** `string` 

---
      
### `location`

> **Данное свойство доступно только для чтения!**

Расположение записи (Реестр, папка startup и т.д.) 

**Тип:** `string` 

---
  
## Методы
      
### `__construct()`
```php
$class = new startupItem() 
```
 





---
      
### `delete()`
```php
$class->delete() : bool 
```
Удалить объект из автозагрузки 



**Возвращаемые значения:** 
`bool` 


---
      
### `getTitle()`
```php
$class->getTitle() : string 
```
Заголовок 



**Возвращаемые значения:** 
`string` 


---
      
### `getCommand()`
```php
$class->getCommand() : string 
```
Команда для запуска 



**Возвращаемые значения:** 
`string` 


---
      
### `getFile()`
```php
$class->getFile() : string 
```
Путь к исполняемому файлу 



**Возвращаемые значения:** 
`string` 


---
      
### `getShortcut()`
```php
$class->getShortcut() : string 
```
Расположение ярлыка для запуска 



**Возвращаемые значения:** 
`string` 


---
      
### `getLocation()`
```php
$class->getLocation() : string 
```
Расположение записи для запуска 



**Возвращаемые значения:** 
`string` 


---
  


