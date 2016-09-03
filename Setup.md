# Установка пакета
**1**. [Скачиваем файл .dnbundle](https://github.com/TsSaltan/DevelNext-Windows/raw/bundle/build/dn-windows-bundle.dnbundle) или [собираем из исходников](https://github.com/jphp-compiler/develnext/blob/master/develnext-sdk/bundle/README.md)

**2**. Открываем в DevelNext свой проект. Во вкладке **проект** в разделе **пакеты** нажимаем **изменить**
[![Скриншот](https://pp.vk.me/c630018/v630018884/4ad51/7p9zM3zk6wM.jpg)](https://pp.vk.me/c630018/v630018884/4ad52/UrywocG-ZhQ.jpg)

**3**. Нажимаем **добавить пакет** и выбираем скачанный файл **.dnbundle**
[![Скриншот](https://pp.vk.me/c630018/v630018884/4ad5a/4vBfXM4_Djg.jpg)](https://pp.vk.me/c630018/v630018884/4ad5b/1jI566viEno.jpg)

**4**. Нажимаем ок, подключаем пакет к проекту и перезапускаем среду
[![Скриншот](https://pp.vk.me/c630018/v630018884/4af42/1Wn3pjZroa4.jpg)](https://pp.vk.me/c630018/v630018884/4af43/5WdC8uw9ueE.jpg)
[![Скриншот](https://pp.vk.me/c630018/v630018884/4b31b/OI24HXiPw4E.jpg)](https://pp.vk.me/c630018/v630018884/4b31c/cyUnKtP9cOo.jpg)

**5** Если всё сделано правильно, во время написания кода появятся соответствующие подсказки.
![](https://pp.vk.me/c630018/v630018884/4b324/wmxiGBdL_I8.jpg)
![](https://pp.vk.me/c630018/v630018884/4b32c/EMhf1MYDQ3M.jpg)

**6** По необходимости прописываем **use**:
```php
use bundle\windows\Windows;
```

# Обновление модуля
**1**. Необходимо отключить модуль от всех форм
![](https://pp.vk.me/c630018/v630018884/4b337/hR8xHjdLLGQ.jpg)

**2**. Во вкладке **проект** удаляем модуль **Windows**
[![Скриншот](https://pp.vk.me/c630018/v630018884/4b33e/IozSK3tnjvE.jpg)](https://pp.vk.me/c630018/v630018884/4b33f/36zBS8n8xUI.jpg)

**3**. Открываем папку проекта и удаляем остатки модуля из проекта:
```
/src/.data/wsh/
/src/app/modules/windows/
```

**4**. Use оставшиеся от модуля:
```php
use app\modules\Windows;
use app\modules\windows\WSH; // Этот класс мог не использоваться
```
заменить на
```php
use bundle\windows\Windows;
use bundle\windows\WindowsScriptHost as WSH; // Этот класс мог не использоваться
```

**5**. Установить пакет расширений по инструкции выше


