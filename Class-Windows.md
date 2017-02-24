В данном классе собраны различные функции для работы с системой
```php
/**
 * --RU--
 * Раскрывает системные переменные (%TEMP%, %APPDATA% и т.д.)
 * @var string $string
 * @return string
 */
public static function expandEnv($string);

/**
 * --RU--
 * Проверить, относится ли текущая система к семейству OS Windows
 * @return bool
 */
public static function isWin();

/**
 * --RU--
 * Проверить, запущена ли программа от имени администратора
 * @return bool
 */
public static function isAdmin();

/**
 * Получить разрядность системы
 * @return string (x64|x86)
 */
public static function getArch();

/**
 * Return system temp directory.
 * --RU--
 * Получить путь ко временной папке
 * @return string
 */
public static function getTemp();

/**
 * Return serial number of a drive.
 * --RU--
 * Получить сериальный номер носителя
 * @param string $drive Буква диска
 * @return string
 */
public static function getDriveSerial($drive);

/**
 * --RU--
 * Получить список подключенных дисков и их характеристик
 * @return array
 */
public static function getDrives();

/**
 * Get full information of current OS.
 * --RU--
 * Получить характеристики операционной системы
 * @return array
 */
public static function getOS();

/**
 * Get full information of current baseboard.
 * --RU--
 * Получить характеристики материнской платы
 * @return string
 */
public static function getMotherboard();

/**
 * Return serial number of current mother board.
 * --RU--
 * Получить серийный номер материнской платы
 * @return string
 */
public static function getMotherboardSerial();

/**
 * --RU--
 * Получить производителя материнской платы
 * @return string
 */
public static function getMotherboardManufacturer();

/**
 * --RU--
 * Получить модель материнской платы
 * @return string
 */
public static function getMotherboardProduct();

/**
 * --RU--
 * Получить вольтаж процессора
 * @return string
 */
public static function getCpuVoltage();

/**
 * --RU--
 * Получить производителя процессора
 * @return string
 */
public static function getCpuManufacturer();

/**
 * --RU--
 * Получить частоту процессора
 * @return string
 */
public static function getCpuFrequency();

/**
 * --RU--
 * Получить серийный номер процессора
 * @return string
 */
public static function getCpuSerial();

/**
 * --RU--
 * Получить модель процессора
 * @return string
 */
public static function getCpuProduct();

/**
 * --RU--
 * Получить характеристики процессора
 * @return string
 */
public static function getCPU();

/**
 * --RU--
 * Получить модель (первой) видеокарты
 * @return string
 */
public static function getVideoProduct();

/**
 * --RU--
 * Получить производителя (первой) видеокарты
 * @return string
 */
public static function getVideoManufacturer();

/**
 * --RU--
 * Получить память (первой) видеокарты
 * @return string
 */
public static function getVideoRAM();

/**
 * --RU--
 * Получить разрешение (первой) видеокарты
 * @return string
 */
public static function getVideoMode();

/**
 * --RU--
 * Получить характеристики всех подключенных видеокарт
 * @return string
 */
public static function getVideo();

/**
 * --RU--
 * Получить характеристики звуковых устройств
 * @return string
 */
public static function getSound();

/**
 * --RU--
 * Получить уникальный UUID системы
 * @return string
 */
public static function getUUID();

/**
 * --RU--
 * Получить ProductName системы
 * @return string
 */
public static function getProductName();

/**
 * Returns mac-address.
 * --RU--
 * Получить MAC-адрес сетевой карты
 * @return string
 */
public static function getMAC();

/**
 * --RU--
 * Получить метку времени (в миллисекундах) запуска системы
 * @return int
 */
public static function getBootUptime();

/**
 * --RU--
 * Получить метку времени (в миллисекундах) работы системы
 * @return int
 */
public static function getUptime();

/**
 * --RU--
 * Получить данные о встроенной батарее
 * @throws WindowsException
 * @return array
 */
public static function getBatteryInfo();

/**
 * --RU--
 * Создать lnk-ярлыка (ссылки на файл)
 * @var string $shortcut Расположение ярлыка
 * @var string $target Ссылка на файл
 * @var string $description=null Описание
 * @return null
 */
public static function createShortcut($shortcut, $target, $description=null);

/**
 * --RU--
 * Получить ссылку на файл lnk-ярлыка
 * @var string $shortcut Расположение ярлыка
 * @return string
 */
public static function getShortcutTarget($shortcut);

/**
 * --RU--
 * Проговорить текст
 * @param string $text Текст
 */
public static function speak($text);
```