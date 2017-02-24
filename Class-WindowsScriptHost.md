> В этом классе собраны методы для вызова системных функций и выполнения скриптов Windows
```php

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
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