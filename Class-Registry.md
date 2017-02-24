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