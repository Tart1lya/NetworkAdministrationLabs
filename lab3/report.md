# Часть 3. Домен и настройка Caddyfile

## Подготовка локального окружения

### 1. Запуск Ubuntu в Docker

Для хранения файлов проекта создали папку:

```bash
mkdir -p "$HOME/network-lab3"
```

Запустили контейнер с подключением рабочей папки и публикацией портов HTTP и HTTPS:

```bash
docker run -d \
  --name lab3-ubuntu \
  --hostname lab3-ubuntu \
  -p 127.0.0.1:80:80 \
  -p 127.0.0.1:443:443 \
  -v "$HOME/network-lab3:/work" \
  -w /work \
  ubuntu:24.04 \
  sleep infinity
```

Папка проекта доступна в контейнере по пути `/work`. Порты опубликованы на адресе `127.0.0.1`, поэтому сайт доступен с локального компьютера.

Проверили состояние контейнера:

```bash
docker ps --filter name=lab3-ubuntu
```

Контейнер перешел в состояние `Up`.

![Контейнер Ubuntu и опубликованные порты](screenshots/part3-02-container.png)

Проверили версию операционной системы:

```bash
docker exec lab3-ubuntu cat /etc/os-release
```

В контейнере установлена Ubuntu 24.04.5 LTS.

![Версия Ubuntu внутри контейнера](screenshots/part3-03-ubuntu.png)

### 2. Установка и проверка Ansible

Установили Ansible и необходимые пакеты:

```bash
docker exec lab3-ubuntu apt-get update
docker exec lab3-ubuntu apt-get install -y ansible curl ca-certificates python3-debian
```

В рабочей директории подготовили файл `ansible.cfg`:

```ini
[defaults]
inventory = inventory/hosts
```

В файле `inventory/hosts` описали локальный хост:

```ini
[my_servers]
local_server ansible_host=localhost ansible_connection=local ansible_python_interpreter=/usr/bin/python3
```

Ansible запускается внутри Ubuntu-контейнера, поэтому `localhost` обозначает сам контейнер.

Проверили выполнение модуля Ansible:

```bash
docker exec lab3-ubuntu ansible my_servers -m ping
```

Получили результат `SUCCESS` и ответ `"ping": "pong"`.

![Успешная проверка Ansible](screenshots/part3-04-ansible-ping.png)

### 3. Установка Caddy с поддержкой DuckDNS

Для получения сертификата без входящих подключений из интернета использовали проверку DNS-01. Для этого установили Caddy с модулем `dns.providers.duckdns`.

В роль `caddy_deploy` включили установку необходимых пакетов, загрузку исполняемого файла Caddy и создание директорий:

- `/etc/caddy` — конфигурация;
- `/usr/share/caddy` — файлы сайта;
- `/var/log/caddy` — журналы.

Основной playbook `caddy_deploy.yml`:

```yaml
---
- name: Install and configure Caddy
  hosts: my_servers
  connection: local
  become: true
  roles:
    - caddy_deploy
```

Запустили установку:

```bash
docker exec lab3-ubuntu ansible-playbook caddy_deploy.yml
```

Проверили версию Caddy и наличие модуля:

```bash
docker exec lab3-ubuntu caddy version
docker exec lab3-ubuntu sh -c 'caddy list-modules | grep duckdns'
```

Установлена версия Caddy 2.11.9. В списке модулей присутствует `dns.providers.duckdns`. Установка завершилась без ошибок.

![Установка Caddy и проверка модуля DuckDNS](screenshots/part3-05-caddy-install.png)

## Домен и настройка Caddyfile

### 1. Регистрация домена

В сервисе DuckDNS зарегистрировали доменное имя `carlia.duckdns.org`.

![Регистрация домена в DuckDNS](screenshots/part3-01-duckdns.png)

Адрес, отображаемый в панели DuckDNS, был автоматически определен сервисом. Для локального открытия сайта использовали отдельное сопоставление имени с адресом в файле `hosts`.

### 2. Настройка локального разрешения имени

В файл `/etc/hosts` на Mac добавили строку:

```text
127.0.0.1 carlia.duckdns.org
```

Таким образом, на данном компьютере домен указывает на локальные порты, опубликованные Docker. 

Проверили разрешение имени:

```bash
dscacheutil -q host -a name carlia.duckdns.org
```

Получили адрес `127.0.0.1`.

![Проверка локального адреса домена](screenshots/part3-06-local-domain.png)

### 3. Переменные и шаблон Jinja2

В файле `roles/caddy_deploy/vars/main.yml` определили домен, корневую директорию сайта и параметры журнала:

```yaml
---
domain_name: carlia.duckdns.org
site_root: /usr/share/caddy
log:
  file: /var/log/caddy/access.log
  level: INFO
```

Создали шаблон `roles/caddy_deploy/templates/Caddyfile.j2`. Конфигурация для части 3:

```jinja2
{{ domain_name }} {
    root * {{ site_root }}
    file_server

    tls {
        dns duckdns {env.DUCKDNS_API_TOKEN}
        propagation_delay 60s
        propagation_timeout -1
    }

    log {
        output file {{ log.file }}
        format json
        level {{ log.level }}
    }
}
```

Модуль `template` подставляет значения переменных и сохраняет готовую конфигурацию в `/etc/caddy/Caddyfile`.

Директива `file_server` включает раздачу статических файлов. Блок `log` настраивает запись запросов в формате JSON.

### 4. Получение сертификата через DNS-01

Для подтверждения владения доменом использовали API DuckDNS. Токен сохранили внутри контейнера в файле `/etc/caddy/duckdns.token`, доступном только пользователю `root`.

Перед запуском Caddy токен передаётся в переменную окружения `DUCKDNS_API_TOKEN`. В шаблоне хранится ссылка на эту переменную, а не само секретное значение. Для задач Ansible, работающих с токеном, установлен параметр `no_log: true`.

При проверке DNS возникал тайм-аут обращения из контейнера к авторитетному DNS-серверу DuckDNS. Поэтому добавили:

```text
propagation_delay 60s
propagation_timeout -1
```

Первая настройка задает задержку перед проверкой, вторая отключает предварительную проверку распространения записи самим Caddy. Проверку владения доменом при выдаче сертификата выполняет Let's Encrypt.

Использование DNS-01 позволило получить доверенный сертификат без публикации локального веб-сервера в интернете.

### 5. Применение конфигурации

В роль добавили задачи:

1. Создание начальной тестовой страницы.
2. Формирование `/etc/caddy/Caddyfile` из шаблона.
3. Проверка конфигурации командой `caddy validate`.
4. Проверка доступности локального API Caddy.
5. Запуск Caddy, если он ещё не работает.
6. Применение новой конфигурации командой `caddy reload`, если шаблон изменился.

Поскольку в контейнере не запущен `systemd`, управление Caddy выполняется через команды `caddy start` и `caddy reload`.

Запустили playbook:

```bash
docker exec lab3-ubuntu ansible-playbook caddy_deploy.yml
```

Выполнение завершилось с `unreachable=0` и `failed=0`.

![Успешное применение конфигурации Caddy](screenshots/part3-07-caddy-configure.png)

### 6. Проверка сайта по HTTPS

В браузере открыли:

```text
https://carlia.duckdns.org
```

Отобразилась подготовленная тестовая страница `Caddy is working!`.

В данной сборке использовался отдельно загруженный исполняемый файл Caddy, поэтому начальную страницу создали задачей Ansible.

![Тестовая страница Caddy](screenshots/part3-08-https.png)

Дополнительно проверили HTTPS командой curl без отключения проверки сертификата:

```bash
curl -I --noproxy '*' \
  --resolve carlia.duckdns.org:443:127.0.0.1 \
  https://carlia.duckdns.org
```

Получили ответ `HTTP/2 200`. Параметр `--resolve` направляет запрос на локальный адрес, сохраняя проверку сертификата для имени `carlia.duckdns.org`.

# Задание 2а. Расширение конфигурации и собственная страница

### 1. Подготовка собственной страницы

Создали файл `roles/caddy_deploy/files/index.html` с собственной страницей. На ней разместили заголовок `Hello world!`, номер лабораторной работы, домен и описание использованных инструментов.

Для автоматической установки страницы добавили задачу:

```yaml
- name: Deploy custom website
  ansible.builtin.copy:
    src: index.html
    dest: "{{ site_root }}/index.html"
    owner: root
    group: root
    mode: '0644'
```

Страница устанавливается в `/usr/share/caddy/index.html`.

### 2. Добавление HTTP-заголовков

В шаблон Caddyfile добавили блок:

```caddyfile
header {
    X-Content-Type-Options "nosniff"
    Referrer-Policy "strict-origin-when-cross-origin"
    X-Lab "lab3-ansible-caddy"
}
```

Назначение заголовков:

- `X-Content-Type-Options: nosniff` запрещает браузеру угадывать MIME-тип содержимого.
- `Referrer-Policy: strict-origin-when-cross-origin` задаёт правила передачи адреса источника запроса.
- `X-Lab: lab3-ansible-caddy` — пользовательский заголовок для проверки расширения конфигурации.

### 3. Развертывание изменений

Повторно запустили playbook:

```bash
docker exec lab3-ubuntu ansible-playbook caddy_deploy.yml
```

Ansible обновил конфигурацию, применил ее через `caddy reload` и скопировал собственную страницу.

Результат выполнения: `ok=10`, `changed=3`, `unreachable=0`, `failed=0`, `skipped=1`. Задача запуска была пропущена, поскольку Caddy уже работал.

![Развертывание собственной страницы и обновлённой конфигурации](screenshots/task2a-01-deploy.png)

### 4. Проверка заголовков

Выполнили:

```bash
curl -I --noproxy '*' \
  --resolve carlia.duckdns.org:443:127.0.0.1 \
  https://carlia.duckdns.org
```

Получили `HTTP/2 200`. В ответе присутствуют все добавленные заголовки:

```text
referrer-policy: strict-origin-when-cross-origin
x-content-type-options: nosniff
x-lab: lab3-ansible-caddy
```

Команда выполнена без параметра `-k`, поэтому проверка доверия к сертификату оставалась включённой.

![Проверка HTTPS и добавленных HTTP-заголовков](screenshots/task2a-02-headers.png)

### 5. Проверка собственной страницы

После обновления страницы в Safari отобразился новый файл `index.html`. В адресной строке видно доменное имя `carlia.duckdns.org`.

![Собственная страница сайта](screenshots/task2a-03-website.png)

## Проверка журнала доступа

После запросов к сайту просмотрели последние две записи журнала:

```bash
docker exec lab3-ubuntu tail -n 2 /var/log/caddy/access.log
```

В журнале присутствуют JSON-записи:

- запрос `HEAD` от curl;
- запрос `GET` от Safari;
- доменное имя `carlia.duckdns.org`;
- статус ответа `200`;
- сведения о TLS и протоколе HTTP/2;
- настроенные заголовки ответа.

Адрес `172.17.0.1` в журнале относится к внутренней сети Docker.

![JSON-журнал запросов к сайту](screenshots/part3-09-access-log.png)
