> Работа с реестром

```php
/**
 * --RU--
 * Путь к разделу реестра
 * @var string
 */
public $path;

/**
 * @param string $path Путь в реестре
 **/
public function __construct($path);

/**
 * Alias __construct
 * @return Registry
 */
public static function of($path);

/**
 * --RU--
 * Полное чтение содержимого раздела (ключ, значения, подразделы)
 * @param bool $recursive = false рекурсивное чтение из подразделов
 * @return array(registryResult)
 */
public function readFully($recursive);

/**
 * --RU--
 * Чтение ключа
 * @param string $key имя ключа
 * @return registryItem
 */
public function read($key);

/**
 * --RU--
 * Добавить новый параметр в реестр
 * @param string $key Имя параметра
 * @param string $value Значение
 * @param string $type Тип переменной (REG_SZ|REG_DWORD|REG_BINARY)
 */
public function add($key, $value, $type);

/**
 * --RU--
 * Создать раздел реестра
 */
public function create();

/**
 * --RU--
 * Удалить раздел реестра
 */
public function delete();

/**
 * --RU--
 * Удалить содержимое раздела
 */
public function clear();

/**
 * --RU--
 * Удалить ключ из реестра
 * @param string $key
 */
public function deleteKey($key);

/**
 * --RU--
 * Поиск по ключам и разделам
 * @param string $search
 * @param bool $recursive = false Искать в подразделах
 * @param bool $fullEqual = false Только полное совпадение
 * @return array[registryResult]
 */
public function search($search, $recursive, $fullEqual);

/**
 * --RU--
 * Поиск по значениям
 * @param string $search
 * @param bool $recursive = false Искать в подразделах
 * @param bool $fullEqual = false Только полное совпадение
 * @return array[registryResult]
 */
public function searchValue($search, $recursive, $fullEqual);
```

### Пример использования
```php
use bundle\windows\Registry;
 
// Поиск по реестру
foreach(Registry::of('HKEY_USERS')->search('S-1-5-21-*') as $item){ 
    var_dump($item->path); 
}
/* output:
string(55) "HKEY_USERS\S-1-5-21-4010451308-21402009-2175576964-1002"
string(63) "HKEY_USERS\S-1-5-21-4010451308-21402009-2175576964-1002_Classes"
*/
 
$reg = new Registry('HKEY_CURRENT_USER\SOFTWARE\test_from_dn');
$reg->create(); // создание ветви
$reg->add('my_key', 'my_value'); // добавление записей
$reg->add('my_key_2', 'my_value'); 
$reg->add('my_new_key', 'my_new_value'); 
 
// Поиск по значениям
$search = $reg->searchValue('my_value');
foreach($search as $items){
	echo '[' . $items->path . "]\n";
	foreach ($items as $item){
		echo $item->key . ' = ' . $item->value . "\n";
	}
}
/* output:
[HKEY_CURRENT_USER\SOFTWARE\test_from_dn]
my_key = my_value
my_key_2 = my_value
*/
```