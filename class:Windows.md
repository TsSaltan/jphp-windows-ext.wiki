# Windows
* **namespace** [`bundle\windows`](bundle/windows)

---
* **Информация о железе**
    * **Диски**
       * `Windows :: `[`getDriveSerial()`](#getdriveserial) - Получить сериальный номер носителя 
       * `Windows :: `[`getDrives()`](#getdrives) - Получить список подключенных дисков и их характеристик 
    * **Материнская плата** 
       * `Windows :: `[`getMotherboard()`](#getmotherboard) - Получить характеристики материнской платы 
       * `Windows :: `[`getMotherboardSerial()`](#getmotherboardserial) - Получить серийный номер материнской платы 
       * `Windows :: `[`getMotherboardManufacturer()`](#getmotherboardmanufacturer) - Получить производителя материнской платы 
       * `Windows :: `[`getMotherboardProduct()`](#getmotherboardproduct) - Получить модель материнской платы 
    * **Процессор**
       * `Windows :: `[`getCpuVoltage()`](#getcpuvoltage) - Получить вольтаж процессора 
       * `Windows :: `[`getCpuManufacturer()`](#getcpumanufacturer) - Получить производителя процессора 
       * `Windows :: `[`getCpuFrequency()`](#getcpufrequency) - Получить максимальную частоту процессора 
       * `Windows :: `[`getCpuSerial()`](#getcpuserial) - Получить серийный номер процессора 
       * `Windows :: `[`getCpuProduct()`](#getcpuproduct) - Получить модель процессора 
       * `Windows :: `[`getCPU()`](#getcpu) - Получить характеристики процессора 
    * **Батарея**
       * `Windows :: `[`getBatteryInfo()`](#getbatteryinfo) - Получить данные о встроенной батарее 
       * `Windows :: `[`getBatteryTimeRemaining()`](#getbatterytimeremaining) - Получить предположительное оставшееся время работы. 
       * `Windows :: `[`getBatteryPercent()`](#getbatterypercent) - Получить процент заряда батареи 
       * `Windows :: `[`getBatteryVoltage()`](#getbatteryvoltage) - Получить напряжение батареи 
       * `Windows :: `[`isBatteryCharging()`](#isbatterycharging) - Находится ли батарея на зарядке 
    * **Прочие устройства**
       * `Windows :: `[`getVideoProduct()`](#getvideoproduct) - Получить модель (первой) видеокарты 
       * `Windows :: `[`getVideoManufacturer()`](#getvideomanufacturer) - Получить производителя (первой) видеокарты 
       * `Windows :: `[`getVideoRAM()`](#getvideoram) - Получить память (первой) видеокарты 
       * `Windows :: `[`getVideoMode()`](#getvideomode) - Получить разрешение (первой) видеокарты 
       * `Windows :: `[`getVideo()`](#getvideo) - Получить характеристики всех подключенных видеокарт 
       * `Windows :: `[`getSound()`](#getsound) - Получить характеристики звуковых устройств 
       * `Windows :: `[`getMAC()`](#getmac) - Получить MAC-адрес сетевой карты 
       * `Windows :: `[`getRAM()`](#getram) - Получить характеристики устройств оперативной памяти 
       * `Windows :: `[`getTotalRAM()`](#gettotalram) - Получить объем оперативной памяти 
       * `Windows :: `[`getFreeRAM()`](#getfreeram) - Получить объем свободной оперативной памяти

* **Информация о системе**
    * `Windows :: `[`expandEnv()`](#expandenv) - Раскрывает системные переменные (%TEMP%, %APPDATA% и т.д.) 
    * `Windows :: `[`isWin()`](#iswin) - Проверить, относится ли текущая система к семейству OS Windows 
    * `Windows :: `[`isAdmin()`](#isadmin) - Проверить, запущена ли программа от имени администратора 
    * `Windows :: `[`getArch()`](#getarch) - Получить разрядность системы 
    * `Windows :: `[`getTemp()`](#gettemp) - Получить путь ко временной папке 
    * `Windows :: `[`getOS()`](#getos) - Получить характеристики операционной системы 
    * `Windows :: `[`getUUID()`](#getuuid) - Получить уникальный UUID системы 
    * `Windows :: `[`getProductName()`](#getproductname) - Получить ProductName системы 
    * `Windows :: `[`getBootUptime()`](#getbootuptime) - Получить время запуска системы 
    * `Windows :: `[`getUptime()`](#getuptime) - Получить время работы системы 
* **Прочие методы**
    * `Windows :: `[`createShortcut()`](#createshortcut) - Создать lnk-ярлык (ссылку на файл) 
    * `Windows :: `[`getShortcutTarget()`](#getshortcuttarget) - Получить ссылку на файл lnk-ярлыка 
    * `Windows :: `[`speak()`](#speak) - Проговорить текст 
    * `Windows :: `[`setBrightnessLevel()`](#setbrightnesslevel) - Установить уровень яркости (Windows 10 only) 
    * `Windows :: `[`getBrightnessLevel()`](#getbrightnesslevel) - Получить уровень яркости (Windows 10 only) 
    * `Windows :: `[`setVolumeLevel()`](#setvolumelevel) - Установить уровень громкости (Windows 10 only) 
    * `Windows :: `[`getVolumeLevel()`](#getvolumelevel) - Получить уровень громкости (Windows 10 only) 
    * `Windows :: `[`setMute()`](#setmute) - Включить / выключить режим "без звука" 
    * `Windows :: `[`getMute()`](#getmute) - Проверить, включен ли режим "без звука" 
    * `Windows :: `[`extractIcon()`](#extracticon) - Проверить, включен ли режим "без звука" 
    * `Windows :: `[`getWallpaper()`](#getwallpaper) - Получить изображение с текущими обоями    
    * `Windows :: `[`setWallpaper()`](#setwallpaper) - Установить обои   
    * `Windows :: `[`getSystem32()`](#getSystem32) - Путь к системной папке windows\system32  
    * `Windows :: `[`ping()`](#ping) - Пинг 
    * `Windows :: `[`isInternetAvaliable()`](#isInternetAvaliable) - Проверить наличие Интернет-соединения 


## Статичные методы
          
### `expandEnv()`
```php
Windows::expandEnv(string $string) : string 
```
Раскрывает системные переменные (%TEMP%, %APPDATA% и т.д.) 

**Список параметров:**
 * **string** `$string` 


**Возвращаемые значения:** 
`string` 

**Пример использования:** 
```php
Windows: :expandEnv('%programdata%\\Windows\\'); // string(23) "C:\ProgramData\Windows\" 
```

---
      
### `isWin()`
```php
Windows::isWin() : bool 
```
Проверить, относится ли текущая система к семейству OS Windows 



**Возвращаемые значения:** 
`bool` 


---
      
### `isAdmin()`
```php
Windows::isAdmin() : bool 
```
Проверить, запущена ли программа от имени администратора 



**Возвращаемые значения:** 
`bool` 


---
      
### `getArch()`
```php
Windows::getArch() : string 
```
Получить разрядность системы 



**Возвращаемые значения:** 
`string` - 'x64' или 'x86' 


---
      
### `getTemp()`
```php
Windows::getTemp() : string 
```
Получить путь ко временной папке 



**Возвращаемые значения:** 
`string` 


---
      
### `getDriveSerial()`
```php
Windows::getDriveSerial(string $drive) : string 
```
Получить сериальный номер носителя 

**Список параметров:**
 * **string** `$drive` - Буква диска 


**Возвращаемые значения:** 
`string` 


---
      
### `getDrives()`
```php
Windows::getDrives() : array 
```
Получить список подключенных дисков и их характеристик 



**Возвращаемые значения:** 
`array` - Двумерный массив с характеристиками каждого подключенного диска 


---
      
### `getOS()`
```php
Windows::getOS() : array 
```
Получить характеристики операционной системы 



**Возвращаемые значения:** 
`array` - Массив с параметрами текущей операционной системы 


---
      
### `getMotherboard()`
```php
Windows::getMotherboard() : string 
```
Получить характеристики материнской платы 



**Возвращаемые значения:** 
`string` 


---
      
### `getMotherboardSerial()`
```php
Windows::getMotherboardSerial() : string 
```
Получить серийный номер материнской платы 



**Возвращаемые значения:** 
`string` 


---
      
### `getMotherboardManufacturer()`
```php
Windows::getMotherboardManufacturer() : string 
```
Получить производителя материнской платы 



**Возвращаемые значения:** 
`string` 


---
      
### `getMotherboardProduct()`
```php
Windows::getMotherboardProduct() : string 
```
Получить модель материнской платы 



**Возвращаемые значения:** 
`string` 


---
      
### `getCpuVoltage()`
```php
Windows::getCpuVoltage() : string 
```
Получить вольтаж процессора 



**Возвращаемые значения:** 
`string` 


---
      
### `getCpuManufacturer()`
```php
Windows::getCpuManufacturer() : string 
```
Получить производителя процессора 



**Возвращаемые значения:** 
`string` 


---
      
### `getCpuFrequency()`
```php
Windows::getCpuFrequency() : string 
```
Получить максимальную частоту процессора 



**Возвращаемые значения:** 
`string` 


---
      
### `getCpuSerial()`
```php
Windows::getCpuSerial() : string 
```
Получить серийный номер процессора 



**Возвращаемые значения:** 
`string` 


---
      
### `getCpuProduct()`
```php
Windows::getCpuProduct() : string 
```
Получить модель процессора 



**Возвращаемые значения:** 
`string` 


---
      
### `getCPU()`
```php
Windows::getCPU() : string 
```
Получить характеристики процессора 



**Возвращаемые значения:** 
`string` 


---
      
### `getVideoProduct()`
```php
Windows::getVideoProduct() : string 
```
Получить модель (первой) видеокарты 



**Возвращаемые значения:** 
`string` 


---
      
### `getVideoManufacturer()`
```php
Windows::getVideoManufacturer() : string 
```
Получить производителя (первой) видеокарты 



**Возвращаемые значения:** 
`string` 


---
      
### `getVideoRAM()`
```php
Windows::getVideoRAM() : string 
```
Получить память (первой) видеокарты 



**Возвращаемые значения:** 
`string` 


---
      
### `getVideoMode()`
```php
Windows::getVideoMode() : string 
```
Получить разрешение (первой) видеокарты 



**Возвращаемые значения:** 
`string` 


---
      
### `getVideo()`
```php
Windows::getVideo() : string 
```
Получить характеристики всех подключенных видеокарт 



**Возвращаемые значения:** 
`string` 


---
      
### `getSound()`
```php
Windows::getSound() : string 
```
Получить характеристики звуковых устройств 



**Возвращаемые значения:** 
`string` 


---
      
### `getRAM()`
```php
Windows::getRAM() : array 
```
Получить характеристики устройств оперативной памяти 



**Возвращаемые значения:** 
`array` 


---
      
### `getTotalRAM()`
```php
Windows::getTotalRAM() : int 
```
Получить объем оперативной памяти 



**Возвращаемые значения:** 
`int` 


---      
### `getFreeRAM()`
```php
Windows::getFreeRAM() : int 
```
Получить объем свободной оперативной памяти (в байтах)



**Возвращаемые значения:** 
`int` 


---
      
### `getUUID()`
```php
Windows::getUUID() : string 
```
Получить уникальный UUID системы 



**Возвращаемые значения:** 
`string` 


---
      
### `getProductName()`
```php
Windows::getProductName() : string 
```
Получить ProductName системы 



**Возвращаемые значения:** 
`string` 


---
      
### `getMAC()`
```php
Windows::getMAC() : string 
```
Получить MAC-адрес сетевой карты 



**Возвращаемые значения:** 
`string` 


---
      
### `getBootUptime()`
```php
Windows::getBootUptime() : int 
```
Получить время запуска системы 



**Возвращаемые значения:** 
`int` - метка времени в миллисекундах 


---
      
### `getUptime()`
```php
Windows::getUptime() : int 
```
Получить время работы системы 



**Возвращаемые значения:** 
`int` - миллисекунды 

**Пример использования:** 
```php
$bootTime = Windows::getUptime();
$time = new Time($bootTime, TimeZone::UTC());
var_dump('ПК работает: ' . ($time->day() - 1) . ' дней ' . $time->hourOfDay() . ' часов ' . $time->minute() . ' минут ' . $time->second() . ' секунд');
// string(46) "ПК работает: 0 дней 1 часов 20 минут 36 секунд" 
```

---
      
### `getBatteryInfo()`
```php
Windows::getBatteryInfo() : array 
```
Получить данные о встроенной батарее 


**Исключение:** 
[`WindowsException`](../wiki/class:WindowsException)

**Возвращаемые значения:** 
`array` 


---
      
### `getBatteryTimeRemaining()`
```php
Windows::getBatteryTimeRemaining() : int 
```
Получить предположительное оставшееся время работы. 


**Исключение:** 
[`WindowsException`](../wiki/class:WindowsException)

**Возвращаемые значения:** 
`int` - миллисекунды. В процессе зарядки АКБ функция может возвращать слишком большие значения 


---
      
### `getBatteryPercent()`
```php
Windows::getBatteryPercent() : int 
```
Получить процент заряда батареи 


**Исключение:** 
[`WindowsException`](../wiki/class:WindowsException)

**Возвращаемые значения:** 
`int` - Значение от 0 до 100 


---
      
### `getBatteryVoltage()`
```php
Windows::getBatteryVoltage() : int 
```
Получить напряжение батареи 


**Исключение:** 
[`WindowsException`](../wiki/class:WindowsException)

**Возвращаемые значения:** 
`int` - милливольты 


---
      
### `isBatteryCharging()`
```php
Windows::isBatteryCharging() : bool 
```
Находится ли батарея на зарядке 


**Исключение:** 
[`WindowsException`](../wiki/class:WindowsException)

**Возвращаемые значения:** 
`bool` 


---
      
### `createShortcut()`
```php
Windows::createShortcut(string $shortcut, string $target, string $description = null) 
```
Создать lnk-ярлык (ссылку на файл) 

**Список параметров:**
 * **string** `$shortcut` - Расположение ярлыка 
 * **string** `$target` - Ссылка на файл 
 * **string** `$description = null` - Описание 




---
      
### `getShortcutTarget()`
```php
Windows::getShortcutTarget(string $shortcut) : string 
```
Получить ссылку на файл lnk-ярлыка 

**Список параметров:**
 * **string** `$shortcut` - Расположение ярлыка 


**Возвращаемые значения:** 
`string` 


---
      
### `speak()`
```php
Windows::speak(string $text) 
```
Проговорить текст 

**Список параметров:**
 * **string** `$text` - Текст 




---
      
### `setBrightnessLevel()`
```php
Windows::setBrightnessLevel(int $level, int $time = 1) 
```
Установить уровень яркости (Windows 10 only) 

**Список параметров:**
 * **int** `$level` - уровень яркости от 0 до 100 
 * **int** `$time = 1` - время в миллисекундах, за которое будет изменет уровень яркости 

**Исключение:** 
[`WindowsException`](../wiki/class:WindowsException)



---
      
### `getBrightnessLevel()`
```php
Windows::getBrightnessLevel() : int 
```
Получить уровень яркости (Windows 10 only) 


**Исключение:** 
[`WindowsException`](../wiki/class:WindowsException)

**Возвращаемые значения:** 
`int` - уровень яркости от 0 до 100 


---
      
### `setVolumeLevel()`
```php
Windows::setVolumeLevel(int $level) 
```
Установить уровень громкости (Windows 10 only) 

**Список параметров:**
 * **int** `$level` - уровень от 0 до 100 

**Исключение:** 
[`WindowsException`](../wiki/class:WindowsException)



---
      
### `getVolumeLevel()`
```php
Windows::getVolumeLevel() : int 
```
Получить уровень громкости (Windows 10 only) 


**Исключение:** 
[`WindowsException`](../wiki/class:WindowsException)

**Возвращаемые значения:** 
`int` - уровень от 0 до 100 


---
      
### `setMute()`
```php
Windows::setMute(bool $value) 
```
Включить / выключить режим "без звука" 

**Список параметров:**
 * **bool** `$value` 

**Исключение:** 
[`WindowsException`](../wiki/class:WindowsException)



---
      
### `getMute()`
```php
Windows::getMute() : bool 
```
Проверить, включен ли режим "без звука" 

**Исключение:** 
[`WindowsException`](../wiki/class:WindowsException)

**Возвращаемые значения:** 
`bool` 


---     
 
### `extractIcon()`
```php
Windows::extractIcon(string $file, string $icon) : bool
```
Извлекает и сохраняет отображаемую в проводнике иконку файла

**Список параметров:**
 * **string** `$file` - Файл, откуда будет извлечена иконка 
 * **string** `$icon` - Путь для сохранения иконки, поддерживаются форматы PNG, JPG, ICO, GIF 

**Исключение:** 
[`WindowsException`](../wiki/class:WindowsException)

**Возвращаемые значения:** 
`bool` 

--- 

### `getWallpaper()`
```php
Windows::getWallpaper() : UXImage
```
Получить изображение с текущими обоями

**Возвращаемые значения:** 
`UXImage` 

---

### `setWallpaper()`
```php
Windows::setWallpaper($image)
```
Установить обои

**Список параметров:**
 * **string|UXImage** `$image`

---

### `getSystem32()`
```php
Windows::getSystem32() : string 
```
Путь к системной папке windows\system32

**Возвращаемые значения:** 
`string` 

---

### `ping()`
```php
Windows::ping(string $domain, int $count = 1, int $length = 32) : array
```
Ping

**Список параметров:**
 * **string** `$domain` - Домен или ip адрес
 * **int** `$count` - Количество запросов
 * **int** `$length` - Размер блока

**Возвращаемые значения:** 
`array` - [min => ms, max => ms, avg => ms, lost => %]

---

### `isInternetAvaliable()`
```php
Windows::isInternetAvaliable() : bool
```
Проверить наличие Интернет-соединения

**Возвращаемые значения:** 
`bool` 

---