# Registry
* **namespace** [`bundle\windows`](bundle/windows)

Класс для работы с реестром Windows 

---

* **Методы**
  * `->`[`__construct()`](#__construct) 
  * `->`[`readFully()`](#readfully) - Полное чтение содержимого раздела (ключ, значения, подразделы) 
  * `->`[`read()`](#read) - Чтение ключа 
  * `->`[`add()`](#add) - Добавить новый параметр в реестр 
  * `->`[`create()`](#create) - Создать раздел реестра 
  * `->`[`delete()`](#delete) - Удалить раздел реестра 
  * `->`[`clear()`](#clear) - Удалить содержимое раздела 
  * `->`[`deleteKey()`](#deletekey) - Удалить ключ из реестра 
  * `->`[`search()`](#search) - Поиск по ключам и разделам 
  * `->`[`searchValue()`](#searchvalue) - Поиск по значениям 


* **Статичные методы** 

  * `Registry :: `[`of()`](#of) - Alias __construct 
  * `Registry :: `[`HKCR()`](#hkcr) - HKEY_CLASSES_ROOT 
  * `Registry :: `[`HKCU()`](#hkcu) - HKEY_CURRENT_USER 
  * `Registry :: `[`HKLM()`](#hklm) - HKEY_LOCAL_MACHINE 
  * `Registry :: `[`HKU()`](#hku) - HKEY_USERS 
  * `Registry :: `[`HKCC()`](#hkcc) - HKEY_CURRENT_CONFIG 


* **Свойства**
  * `->`[`path`](#path) - Путь к разделу реестра 


## Свойства
    
### `path`

> **Данное свойство доступно только для чтения!**

Путь к разделу реестра 

**Тип:** `string` 

---

## Методы
          
### `__construct()`
```php
$class = new Registry(string $path) 
```
 

**Список параметров:**
 * **string** `$path` - Путь в реестре 

---
                              
### `readFully()`
```php
$class->readFully(bool $recursive = false) : array 
```
Полное чтение содержимого раздела (ключ, значения, подразделы) 

**Список параметров:**
 * **bool** `$recursive = false` - рекурсивное чтение из подразделов 


**Возвращаемые значения:** 
`array` - массив экземпляров класса [`registryResult`](../wiki/class:result\registryResult) 

---
      
### `read()`
```php
$class->read(string $key) : \registryItem 
```
Чтение ключа 

**Список параметров:**
 * **string** `$key` - имя ключа 


**Возвращаемые значения:** 
[`registryItem`](../wiki/class:registryItem) 

**Пример использования**
```php
$version = Registry::of('HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Internet Explorer')->read('Version')->value;
var_dump('IE Version: ' . $version);
```

---
      
### `add()`
```php
$class->add(string $key, string $value, string $type) 
```
Добавить новый параметр в реестр 

**Список параметров:**
 * **string** `$key` - Имя параметра 
 * **string** `$value` - Значение 
 * **string** `$type` - Тип переменной (REG_SZ|REG_DWORD|REG_BINARY) 


**Пример использования**
```php
$reg = new Registry('HKEY_CURRENT_USER\SOFTWARE\test_from_dn');
$reg->add('my_key', 'my_value'); // добавление записей
$reg->add('my_key_2', 'my_value'); 
```

---
      
### `create()`
```php
$class->create() 
```
Создать раздел реестра 

**Пример использования**
```php
$reg = new Registry('HKEY_CURRENT_USER\SOFTWARE\test_from_dn');
$reg->create(); // создание ветви
```

---
      
### `delete()`
```php
$class->delete() 
```
Удалить раздел реестра 





---
      
### `clear()`
```php
$class->clear() 
```
Удалить содержимое раздела 





---
      
### `deleteKey()`
```php
$class->deleteKey(string $key) 
```
Удалить ключ из реестра 

**Список параметров:**
 * **string** `$key` 




---
      
### `search()`
```php
$class->search(string $search, bool $recursive = false, bool $fullEqual = false) : array 
```
Поиск по ключам и разделам 

**Список параметров:**
 * **string** `$search` 
 * **bool** `$recursive = false` - Искать в подразделах 
 * **bool** `$fullEqual = false` - Только полное совпадение 


**Возвращаемые значения:** 
`array` - массив экземпляров класса [`registryResult`](../wiki/class:result\registryResult) 

**Пример использования**
```php
foreach(Registry::of('HKEY_USERS')->search('S-1-5-21-*') as $item){ 
    var_dump($item->path); 
}
```

---
      
### `searchValue()`
```php
$class->searchValue(string $search, bool $recursive = false, bool $fullEqual = false) : array 
```
Поиск по значениям 

**Список параметров:**
 * **string** `$search` 
 * **bool** `$recursive = false` - Искать в подразделах 
 * **bool** `$fullEqual = false` - Только полное совпадение 


**Возвращаемые значения:** 
`array` - массив экземпляров класса [`registryResult`](../wiki/class:result\registryResult) 

**Пример использования**
```php
$reg = new Registry('HKEY_CURRENT_USER\SOFTWARE\test_from_dn');
$reg->create(); // создание ветви
$reg->add('my_key', 'my_value'); // добавление записей
$reg->add('my_key_2', 'my_value'); 
$reg->add('my_new_key', 'my_new_value'); 
 
// Поиск по значениям
$search = $reg->searchValue('my_val*');
foreach($search as $items){
	echo '[' . $items->path . "]\n";
	foreach ($items as $item){
		echo $item->key . ' = ' . $item->value . "\n";
	}
}
```

---
      
## Статичные методы
              
### `of()`
```php
Registry::of() : \Registry 
```
Alias __construct 



**Возвращаемые значения:** 
[`Registry`](../wiki/class:Registry) 


---
      
### `HKCR()`
```php
Registry::HKCR() : \Registry 
```
HKEY_CLASSES_ROOT 



**Возвращаемые значения:** 
[`Registry`](../wiki/class:Registry) 


---
      
### `HKCU()`
```php
Registry::HKCU() : \Registry 
```
HKEY_CURRENT_USER 



**Возвращаемые значения:** 
[`Registry`](../wiki/class:Registry) 


---
      
### `HKLM()`
```php
Registry::HKLM() : \Registry 
```
HKEY_LOCAL_MACHINE 



**Возвращаемые значения:** 
[`Registry`](../wiki/class:Registry) 


---
      
### `HKU()`
```php
Registry::HKU() : \Registry 
```
HKEY_USERS 



**Возвращаемые значения:** 
[`Registry`](../wiki/class:Registry) 


---
      
### `HKCC()`
```php
Registry::HKCC() : \Registry 
```
HKEY_CURRENT_CONFIG 



**Возвращаемые значения:** 
[`Registry`](../wiki/class:Registry) 


---
                                          
