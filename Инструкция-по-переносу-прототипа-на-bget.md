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