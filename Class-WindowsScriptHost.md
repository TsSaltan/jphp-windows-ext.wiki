> В этом классе собраны методы для вызова системных функций и выполнения скриптов Windows

```php
/**
 * --RU--
 * Выполнить команду
 * @param string $command
 * @param array $params Параметры для замены (в запросе можно передать именованные параметры, как в PDO)
 * @param bool $saveCache Хранить запрос в кеше
 * @param string $charset Кодировка ответа
 * @return string
 * @throws WindowsException
 */
public static function cmd($command, $params = [], $saveCache = false, $charset = 'cp866');

/**
 * --RU--
 * Сделать запрос к WMIC
 * @param string $query
 * @param bool $saveCache Хранить запрос в кеше
 * @return array
 * @throws WindowsException
 */
public static function WMIC($query, $saveCache = false);
 
/**
 * --RU--
 * Выполнить скрипт PowerShell (должен располагаться в одну строку)
 * @param string $query
 * @param array $params Параметры для замены
 * @return string
 * @throws WindowsException
 */
public static function PowerShell($query, $params = []);
 
/**
 * --RU--
 * Выполнить скрипт vbScript (должен располагаться в одну строку)
 * @param string $query
 * @return string
 * @throws WindowsException
 */
public static function vbScript($query);

```