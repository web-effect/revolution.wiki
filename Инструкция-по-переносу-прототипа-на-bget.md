### Настройки php 7.1: ###
* session.gc_probability = 1
* session.gc_divisor = 100
* opcache.revalidate_freq = 0
* memory_limit = 3G
* zlib.output_compression = on
* zlib.output_compression_level = 5

_Настройки указываются там же где и версия php - в настройках параметров php_

### Пароли, префиксы, суффиксы: ###
Предварительно сгенерировать при помощи сервиса [http://genpas.peter23.com](http://genpas.peter23.com) три строки:
* 16 длинной, включая спецсимволы - будет паролем к БД
* 8 длинной, без спецсимволов - будет суффиксом папки connectors
* 6 длинной, без спецсимволов - будет префиксом БД

### Перенос
- Перенести файловую систему и базу данных
- Изменить суффикс папки backend/connectors
- Изменить префикс таблиц в базе данных (выбрать все таблицы и в массовых действиях выбрать пункт "Заменить префикс таблицы")
- Изменить пути и пароли в core/config/config.inc.php
- Изменить пути в config.core.php, backend/config.core.php, backend/connectors_suffix/config.core.php
- Удалить core/cache
- Зайти в админку
- Изменить путь к ядру для источника файлов 02-Ядро