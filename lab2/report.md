# Часть 1. Логирование Nextcloud

### 1. Подготовка стенда

В файле docker-compose.yml описали семь сервисов.

- nextcloud запускает тестовое приложение, для которого собираются логи и проверяется состояние.
- loki принимает и хранит логи.
- promtail читает логи из файлов и отправляет их в Loki.
- grafana отображает логи и состояние Nextcloud.
- postgres-zabbix хранит данные Zabbix.
- zabbix-server выполняет проверки.
- zabbix-web-nginx-pgsql предоставляет веб-интерфейс Zabbix.

### 2. Настройка общего тома и Promtail

Для передачи файла логов между Nextcloud и Promtail использовали общий том nc-data. В контейнере Nextcloud он подключён к /var/www/html/data, а в контейнере Promtail - к /opt/nc_data. Файл /var/www/html/data/nextcloud.log в Nextcloud доступен сборщику по пути /opt/nc_data/nextcloud.log. В Promtail том подключён в режиме только для чтения.

В файле promtail_config.yml указали адрес Loki, путь к файлам логов и метку job.

```yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /var/lib/promtail/positions.yaml

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: nextcloud
    static_configs:
      - targets:
          - localhost
        labels:
          job: nextcloud_logs
          __path__: /opt/nc_data/*.log
```

Имя loki разрешается внутри сети Docker Compose. Метка job со значением nextcloud_logs позволяет выделять записи Nextcloud при поиске. Для файла позиций чтения positions.yaml выделили том promtail-positions. Данные Loki хранятся в отдельном томе loki-data и сохраняются при пересоздании контейнера.

### 3. Запуск контейнеров

Из папки lab2 проверили конфигурацию и запустили сервисы.

```bash
docker compose -p lab2 config --quiet
docker compose -p lab2 up -d --wait
docker compose -p lab2 ps
```

На скриншоте первого запуска проект назывался lab1. Docker скачал образы, создал сеть и тома, запустил контейнеры. При контрольном запуске проекта lab2 все семь сервисов перешли в состояние Up, а PostgreSQL прошёл проверку готовности.

![Загрузка образов и запуск контейнеров](screenshots/part1-01-compose-up.png)

### 4. Первоначальная настройка Nextcloud

В браузере открыли http://localhost:8080 и создали учётную запись администратора Nextcloud. Для учебного стенда использовали SQLite. После установки и входа открылась главная страница приложения.

![Главная страница Nextcloud после установки](screenshots/part1-02-nextcloud-dashboard.png)

### 5. Проверка файла логов Nextcloud

В контейнере Nextcloud проверили наличие файла nextcloud.log и вывели его последние строки.

```bash
docker compose -p lab2 exec nextcloud sh -c \
  'ls -l /var/www/html/data/nextcloud.log && tail -n 10 /var/www/html/data/nextcloud.log'
```

Файл содержал записи в формате JSON. На скриншоте видны предупреждения и ошибка, зарегистрированные во время первоначальной настройки.

![Наличие и содержимое файла nextcloud.log](screenshots/part1-03-nextcloud-log.png)

### 6. Проверка чтения логов через Promtail

Для проверки работы сборщика просмотрели журнал контейнера Promtail.

```bash
docker compose -p lab2 logs --tail=100 promtail
```

В журнале появились сообщения об источнике /opt/nc_data/*.log с меткой job="nextcloud_logs". По сообщениям `Seeked /opt/nc_data/nextcloud.log` и `tail routine: started` проверили, что Promtail открыл нужный файл и начал отслеживать новые записи.

![Promtail обнаружил файл и начал чтение логов](screenshots/part1-04-promtail-log.png)

---

# Часть 2. Мониторинг

### Шаг 1. Импорт шаблона Zabbix

Открыли веб-интерфейс Zabbix на http://localhost:8082. В разделе Data collection > Templates импортировали файл template.yml. После импорта в группе Templates/Applications появился шаблон Test ping template.

Элемент `Nextcloud: ping service` с ключом nextcloud.ping выполняет HTTP-запрос к `http://{HOST.HOST}/status.php`. Zabbix разбирает ответ и извлекает поле `$.body.maintenance`. Значение false заменяется на healthy, значение true - на unhealthy.

### Шаг 2. Добавление хоста Nextcloud

Добавили nextcloud в список доверенных доменов, чтобы Nextcloud принимал запросы по этому имени внутри сети Docker Compose.

```bash
docker compose -p lab2 exec -u www-data nextcloud \
  php occ config:system:set trusted_domains 1 --value="nextcloud"
```

В разделе Data collection > Hosts создали хост. В поле Host name указали nextcloud, в поле Visible name - Nextcloud. Выбрали группу Applications и привязали шаблон Test ping template.

### Шаг 3. Проверка последнего значения

В разделе Monitoring > Latest data проверили элемент `Nextcloud: ping service` у хоста Nextcloud. После первого опроса он получил значение healthy. Проверка выполняется раз в минуту.

![Значение healthy для Nextcloud в Latest data](screenshots/part2-01-zabbix-latest-data.png)

### Шаг 4. Проверка срабатывания триггера

Включили режим обслуживания Nextcloud.

```bash
docker compose -p lab2 exec -u www-data nextcloud php occ maintenance:mode --on
```

После очередного опроса значение сменилось на unhealthy. В разделе Monitoring > Problems появилась проблема "Nextcloud is in maintenance mode" со статусом PROBLEM.

![Срабатывание триггера Zabbix](screenshots/part2-02-zabbix-problem.png)

Затем выключили режим обслуживания.

```bash
docker compose -p lab2 exec -u www-data nextcloud php occ maintenance:mode --off
```

При следующем опросе вернулось значение healthy, а проблема перешла в состояние RESOLVED.

![Закрытие проблемы после выключения режима обслуживания](screenshots/part2-03-zabbix-resolved.png)

---

# Часть 3. Визуализация

### 1. Подключение источников данных

При проверке версий из методички Grafana 11.2.0 с плагином Zabbix 4.5.4 получала ошибку HTTP 400 от API Zabbix 6.4.21. В docker-compose.yml указали Grafana 11.6.14 и плагин 6.10.2. Grafana устанавливает и включает плагин при запуске.

В конфигурации Grafana описали два источника данных. Для Loki использовали адрес http://loki:3100, для Zabbix - http://zabbix-front:8080/api_jsonrpc.php. При проверке подключений оба источника вернули статус OK.

### 2. Проверка запросов в Explore

Для Loki выполнили запрос `{job="nextcloud_logs"}`. Записи Nextcloud появились в Explore. Для проверки фильтра добавили условие по тексту записи.

```logql
{job="nextcloud_logs"} |= "lab2-report-check"
```

После фильтрации в выдаче осталась запись о неудачном тестовом входе. Также проверили выбор записей по метке filename и фильтрацию по полю level после разбора JSON.

![Запрос к Loki с фильтром по тексту в Explore](screenshots/part3-01-grafana-loki-explore.png)

Для Zabbix выбрали тип запроса Text, группу Applications, хост Nextcloud и элемент `Nextcloud: ping service`. В поле Text filter указали `^healthy$`. В результате появилось значение healthy для ключа nextcloud.ping.

![Результат текстового запроса к Zabbix в Explore](screenshots/part3-02-grafana-zabbix-explore.png)

---

## Выполнение задания

### Шаг 1. Дашборд состояния Nextcloud

Создали дашборд с панелью Stat. Она показывает последнее значение элемента nextcloud.ping за выбранный период. Значение healthy отображается зелёным цветом, unhealthy - красным. При включении режима обслуживания плашка стала красной, после восстановления Nextcloud снова стала зелёной.

![Состояние HEALTHY после восстановления Nextcloud](screenshots/task-01-grafana-healthy.png)

![Состояние UNHEALTHY в режиме обслуживания](screenshots/task-02-grafana-unhealthy.png)

### Шаг 2. Дашборд с таблицей логов

Создали отдельный дашборд с панелью Table. В запросе к Loki указали метку job и путь к журналу, который читает Promtail.

```logql
{job="nextcloud_logs", filename="/opt/nc_data/nextcloud.log"}
```

В таблице оставили столбцы Time и Line. Записи отсортировали по времени в порядке убывания, чтобы новые события отображались сверху.

![Таблица логов Nextcloud в Grafana](screenshots/task-03-grafana-log-table.png)

---

## Ответы на дополнительные вопросы

### 1. Чем SLO отличается от SLA?

SLO (Service Level Objective) - целевое значение показателя уровня сервиса за заданный период. Например, целевой уровень доступности за месяц равен 99,9%. SLA (Service Level Agreement) - соглашение поставщика с пользователями, в котором фиксируются обязательства по уровню сервиса и последствия их нарушения, например компенсация. [Google SRE, Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)

### 2. Чем отличается инкрементальный бэкап от дифференциального?

Инкрементальный бэкап содержит изменения с момента предыдущей резервной копии. Для восстановления нужны последняя полная копия и все последующие инкрементальные копии до нужной точки. Дифференциальный бэкап содержит изменения с момента последней полной копии. Для восстановления достаточно полной копии и дифференциальной копии за нужную дату. [IBM Redbooks, System Storage Business Continuity](https://www.redbooks.ibm.com/redbooks/pdfs/sg246548.pdf#page=195)

### 3. В чем разница между мониторингом и observability?

Мониторинг отслеживает заранее выбранные показатели и сообщает, когда срабатывает заданное условие. В этой работе Zabbix фиксировал переход Nextcloud в режим обслуживания. Observability (наблюдаемость) - способность понять внутреннее состояние системы по её метрикам, логам и трассировкам, в том числе выяснить причину сбоя, который заранее не предусмотрели в проверках. [OpenTelemetry, Observability Primer](https://opentelemetry.io/docs/concepts/observability-primer/)
