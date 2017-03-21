# Task
* **namespace** [`bundle\windows`](bundle/windows)

---

* **Статичные методы** 

  * `Task :: `[`getList()`](#getlist) - Получить список процессов 
  * `Task :: `[`findByPID()`](#findbypid) - Поиск процесса по PID 
  * `Task :: `[`find()`](#find) - Поиск процесса по имени образа 
  * `Task :: `[`findByTitle()`](#findbytitle) - Поиск процесса по заголовку окна 
  * `Task :: `[`exists()`](#exists) - Существует ли процесс с таким именем образа 
  * `Task :: `[`pidExists()`](#pidexists) - Существует ли процесс с таким PID 
  * `Task :: `[`titleExists()`](#titleexists) - Существует ли процесс с таким заголовком окна 




## Статичные методы
      
### `getList()`
```php
Task::getList() : \result\taskResult 
```
Получить список процессов 



**Возвращаемые значения:** 
[`taskResult`](../wiki/class:result\taskResult) 


---
      
### `findByPID()`
```php
Task::findByPID(int $pid) : \result\taskItem | false 
```
Поиск процесса по PID 

**Список параметров:**
 * **int** `$pid` 


**Возвращаемые значения:** 
[`taskItem`](../wiki/class:result\taskItem) | false 


---
      
### `find()`
```php
Task::find(string $name) : \result\taskResult | false 
```
Поиск процесса по имени образа 

**Список параметров:**
 * **string** `$name` 


**Возвращаемые значения:** 
[`taskResult`](../wiki/class:result\taskResult) | false 

**Пример использования:** 
```php
$tasks = Task::find('explorer.exe');
$tasks->kill(); // убить процесс
```
```php
$tasks = Task::find('opera.exe');

$tab = null;
$memory = 0;

foreach($tasks as $task){
	if(!is_null($task->title))$tab = $task->title;
	$memory += $task->memory;
}

echo "opera.exe использует " . $tasks->length() . " процессов \n";
echo "Используемая память " . round($memory / 1024 / 1024, 3) . " MiB \n";
echo "Активная вкладка: " . $tab;
$tasks->kill();
```

---
      
### `findByTitle()`
```php
Task::findByTitle(string $title) : \result\taskResult | false 
```
Поиск процесса по заголовку окна 

**Список параметров:**
 * **string** `$title` 


**Возвращаемые значения:** 
[`taskResult`](../wiki/class:result\taskResult) | false 


---
      
### `exists()`
```php
Task::exists(string $name) : bool 
```
Существует ли процесс с таким именем образа 

**Список параметров:**
 * **string** `$name` 


**Возвращаемые значения:** 
`bool` 


---
      
### `pidExists()`
```php
Task::pidExists(int $pid) : bool 
```
Существует ли процесс с таким PID 

**Список параметров:**
 * **int** `$pid` 


**Возвращаемые значения:** 
`bool` 


---
      
### `titleExists()`
```php
Task::titleExists(string $title) : bool 
```
Существует ли процесс с таким заголовком окна 

**Список параметров:**
 * **string** `$title` 


**Возвращаемые значения:** 
`bool` 


---
          

