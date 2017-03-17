# WindowsScriptHost
* **namespace** [`bundle\windows`](bundle/windows)
* **parent** [`bundle\asdas\parentClass`](../class:https://github.com/TsSaltan/DevelNext-Windows/tree/bundle/src/vendor/develnext.bundle.windows.WindowsBundle/)
* **child** [`bundle\asdas\childClass1`](../class:https://github.com/TsSaltan/DevelNext-Windows/tree/bundle/src/vendor/develnext.bundle.windows.WindowsBundle/), [`bundle\asdas\childClass2`](../class:https://github.com/TsSaltan/DevelNext-Windows/tree/bundle/src/vendor/develnext.bundle.windows.WindowsBundle/)

Методы класса позволяют вызывать функции API Windows, выполнять системные скрипты 

---

* **Статичные методы** 

  * `WindowsScriptHost :: `[`cmd()`](#cmd) - Выполнить команду 
  * `WindowsScriptHost :: `[`WMIC()`](#wmic) - Сделать запрос к WMIC 
  * `WindowsScriptHost :: `[`PowerShell()`](#powershell) - Выполнить скрипт PowerShell (должен располагаться в одну строку) 
  * `WindowsScriptHost :: `[`vbScript()`](#vbscript) - Выполнить скрипт vbScript (должен располагаться в одну строку) 



## Статичные методы
              
### `cmd()`
```php
WindowsScriptHost::cmd(string $command, array $params = array(), string $charset = 'cp866') : string 
```
Выполнить команду 

**Список параметров:**
 * **string** `$command` 
 * **array** `$params = array()` - параметры для замены (в запросе можно передать именованные параметры, как в PDO) 
 * **string** `$charset = 'cp866'` - кодировка ответа (в командной строке по умолчанию cp866) 

**Исключение:** 
[`WindowsException`](../class:WindowsException)

**Возвращаемые значения:** 
`string` 


---
      
### `WMIC()`
```php
WindowsScriptHost::WMIC(string $query) : array 
```
Сделать запрос к WMIC 

**Список параметров:**
 * **string** `$query` 

**Исключение:** 
[`WindowsException`](../class:WindowsException)

**Возвращаемые значения:** 
`array` 


---
      
### `PowerShell()`
```php
WindowsScriptHost::PowerShell(string $query, array $params = array(), bool $wait = true) : string 
```
Выполнить скрипт PowerShell (должен располагаться в одну строку) 

**Список параметров:**
 * **string** `$query` 
 * **array** `$params = array()` - параметры для замены 
 * **bool** `$wait = true` - ожидать окончания 

**Исключение:** 
[`WindowsException`](../class:WindowsException)

**Возвращаемые значения:** 
`string` 


---
      
### `vbScript()`
```php
WindowsScriptHost::vbScript(string $query) : string 
```
Выполнить скрипт vbScript (должен располагаться в одну строку) 

**Список параметров:**
 * **string** `$query` 

**Исключение:** 
[`WindowsException`](../class:WindowsException)

**Возвращаемые значения:** 
`string` 


---
  