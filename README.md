#  Prometheus + Grafana
Существует множество инструментов для мониторинга веб-сайтов, каждый из которых имеет свои особенности и преимущества
Prometheus
Pingdom
UptimeRobot
New Relic 
StatusCake
Zabbix
лично я всегда выбираю Prometheus
- Оптимален для отказоустойчивости
- Сам собирает метрики с серверов, даже если они временно недоступны в отличие от Zabbix, где агенты могут потерять данные.
- Мониторинг Prometheus: Проверяет доступность сайта с разных точек (HTTP, TCP, DNS)
- Открытый исходный код
дальше базовый стек мониторинга Prometheus + Grafana + Alertmanager.
для алертинга я выбираю telegram как по мне самый удобный способ
Мгновенная доставка (1-2 сек)
- Полностью бесплатно
- Поддержка интерактивных кнопок
- Кроссплатформенность
- и для этого нужно TOKEN и CHAT_ID
- Для обеспечения бесперебойной работы бота рекомендуется развертывание его в качестве systemd-сервиса. Конфигурация сервиса, размещаемая в /etc/systemd/system/telegram_bot.service позволяет автоматически запускать бот при загрузке системы и контролировать его работу стандартными средствами Linux.
- Для обеспечения безопасности бота, доступ к нему осуществляется только по конкретному chat_id
- Архитектура мониторинга веб-сервера Apache включает в себя процесс сбора метрик и логов с Apache, их обработку с помощью Prometheus, а также формирование алертов и передачу данных в Telegram-бот для оперативного уведомления администраторов о возможных проблемах.
- Apache apache_accesses_total, apache_workers	
- Сервер CPU, RAM, Disk Prometheus + node_exporter
- Сайт  HTTP-доступность

<img width="305" height="275" alt="Снимок экрана 2026-12-17 225031" src="https://github.com/user-attachments/assets/35019fe0-28b5-4636-84cf-36c7fa920453" />

Установка  Apache 
-wget https://github.com/Lusitaniae/apache_exporter/releases/download/v0.11.0/apache_exporter-0.11.0.linux-amd64.tar.gz
Установка Prometheus
-wget https://github.com/prometheus/prometheus/releases/download/v2.37.0/prometheus-2.37.0.linux-amd64.tar.gz
-
-<img width="552" height="257" alt="Снимок экрана 2026-12-17 222609" src="https://github.com/user-attachments/assets/4fcca545-ceba-4fc6-8d81-b00a33e15ce4" />

Скрипт для ежедневного бэкапа внутри системы 
#!/bin/bash
duplicity incremental \
  --no-encryption \
  /var/lib/prometheus \
  file:///backup/prometheus \
Валидация бэкапов
# Проверка последнего бэкапа
duplicity verify \
  file:///backup/prometheus \

apache 
Основой для мониторинга служит модуль mod_status, конфигурация которого задается в файле /etc/apache2/mods-available/status.conf.
В конфигурационном файле /etc/monit/conf-enabled/apache заданы условия проверки: контроль PID-файла процесса, проверка доступности порта 80 по HTTP-протоколу. При обнаружении проблем monit автоматически инициирует перезапуск сервиса, а при многократных сбоях (3 перезапуска в течение 5 циклов) генерирует оповещение для администратора.
Дополнительный уровень отказоустойчивости обеспечивается интеграцией с systemd, который контролирует состояние сервиса Apache и может автоматически восстанавливать его работу при сбоях. 
Настройка модуля mod_status
Конфигурация в /etc/apache2/mods-available/status.conf
<Location /server-status>
     Дополнительные IP для мониторинга
    Require ip 192.168.1.1 (тут должен быть ваш ip) 
</Location>
Автоматическое восстановление через monit
 /etc/monit/conf-enabled/apache
check process apache with pidfile /var/run/apache2/apache2.pid
    start program = "/etc/init.d/apache2 start"
    stop program = "/etc/init.d/apache2 stop"
    if failed port 80 protocol http then restart
Проверить работоспособность и доступность ключевых сервисов (Apache HTTP Server и Prometheus Alertmanager),
<img width="401" height="148" alt="Снимок экрана 2026-12-17 223302" src="https://github.com/user-attachments/assets/7347908d-c58a-46ce-8eb7-097ef8ab87a7" />

Приведенный фрагмент файла prometheus.yml настраивает сбор метрик с Apache-сервера через Apache Exporter
<img width="373" height="175" alt="Снимок экрана 2026-12-17 223351" src="https://github.com/user-attachments/assets/a250835a-2693-4ed9-850f-f26345e3de64" />

В случае, если Prometheus не имеет прямого доступа к удалённому хосту, возможно использование SSH-туннеля для проброса порта экспортера
<img width="514" height="172" alt="Снимок экрана 2026-12-17 223636" src="https://github.com/user-attachments/assets/6f367e59-986a-48ba-92f5-cd436564dda9" />
Prometheus (9090) — не доступен из вне
Доступ только по IP-адресам доверенной сети
<img width="366" height="134" alt="Снимок экрана 2026-12-17 223707" src="https://github.com/user-attachments/assets/f0958bc9-0ebb-4d49-8d87-be02b36014cc" />

Дальше идет настройка Grafana все и всё настраивают под свои задачи и лишь демонстрирую работу 
<img width="1209" height="635" alt="Снимок экрана 2026-12-17 224135" src="https://github.com/user-attachments/assets/af589435-0f15-4539-8533-6428d2450f34" />

-   Реализация бота 
- last_stats и last_update. Первая предназначена для хранения последних собранных показателей системы, вторая - для отслеживания времени последнего обновления данных в UNIX-формате.
<img width="395" height="140" alt="Снимок экрана 2026-12-17 221531" src="https://github.com/user-attachments/assets/3291d355-9c2b-46ab-8144-8c89014abc5c" />

get_stats() для сбора ключевых показателей производительности сервера. Функция использует глобальные переменные last_stats и last_update для кэширования результатов и контроля частоты обновления данных. 
<img width="430" height="95" alt="Снимок экрана 2026-12-17 221826" src="https://github.com/user-attachments/assets/956fe517-1779-4530-ba94-e60d41ddfc08" />

send_status реагирует на вызов функции get_stats(), отправляя в чат актуальную статистику состояния сервера через метод bot.send_message(). Второй обработчик send_links активируется при получении специальной команды (в данном случае символа "@") и инициализирует создание интерактивной клавиатуры для навигации.
<img width="405" height="82" alt="Снимок экрана 2026-12-17 222038" src="https://github.com/user-attachments/assets/5a77c8bf-1f9d-44d7-8aa8-6f3a0b55cafb" />
telgram
<img width="394" height="290" alt="Снимок экрана 2026-12-17 222129" src="https://github.com/user-attachments/assets/50518eee-4cc6-4d70-aa5c-ba20f832a939" />

тест 
<img width="228" height="87" alt="Снимок экрана 2026-12-17 223110" src="https://github.com/user-attachments/assets/f99a5bcd-68b1-4d78-8fc9-1da850eb1caa" />

Уведомление пришло в течение 2–3 секунд после срабатывания правила.

В процессе выполнения проекта были рассмотрены теоретические основы построения систем мониторинга, проведён анализ существующих решений, таких как Prometheus, Zabbix, Pingdom и Datadog. По результатам сравнительного анализа обоснован выбор стека Prometheus + Grafana + Telegram-бот как оптимального решения для малого веб-проекта на базе VDS с ограниченными ресурсами.
т
