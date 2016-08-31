## DevelNext Windows Bundle
Пакет расширений добавляет функционал для работы с системными функциями ОС Windows. 
Включает в себя: работу с реестром, автозапуском, получение характеристик железа, параметров ОС и прочее.
Корректно работает с русскоязычными символами.

### Changelog
```
--- 0.5 ---
[Change] Модуль переделан в пакет расширений
[Add] Встроена утилита nircmd, что позволило расширить функционал
[Add] Windows::getArch()
[Add] Windows::scanNetwork()
[Add] Windows::expandEnv()
[Add] Windows::setVolume()
[Add] Windows::setBrightness()
[Add] Windows::emptyBin()
[Add] Windows::speak()

--- 0.4.0.3 ---
[Fix] Windows::regRead();

--- 0.4.0.2 ---
[Add] Windows::getAdmin();
[Fix] Windows::getMAC();
```