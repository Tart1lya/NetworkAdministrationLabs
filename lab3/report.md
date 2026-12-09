# Часть 1. Установка и настройка Ansible

### 1. Подготовка стенда

Для контрольного запуска использовали Debian 13 в Docker Desktop на Mac. Подключили папку lab3 к контейнеру по пути /lab3 и опубликовали порты только на локальном адресе Mac.

```bash
docker run -d --rm --name netadmin-lab3-clean \
  -p 127.0.0.1:18083:80 -p 127.0.0.1:18443:443 \
  --mount "type=bind,src=$PWD/lab3,dst=/lab3,readonly" \
  --workdir /lab3 debian:13-slim sleep infinity
docker exec -it netadmin-lab3-clean bash
```

В контейнере установили Python, создали виртуальное окружение и установили Ansible через pip. Команды Ansible выполняли из /lab3.

```bash
apt-get update
apt-get install -y --no-install-recommends ca-certificates python3-apt python3-venv
python3 -m venv /opt/ansible
source /opt/ansible/bin/activate
python -m pip install ansible
ansible --version
```

### 2. Настройка inventory и проверка подключения

В файле ansible.cfg указали путь к inventory. В inventory/hosts добавили группу my_servers и хост local_server с адресом localhost. Параметр `-c local` выполняет модули внутри того же контейнера.

```bash
ansible-inventory --graph
ansible my_servers -m ping -c local
```

В группе my_servers появился local_server. Модуль ping завершился со статусом SUCCESS и вернул "pong".

### 3. Создание и удаление тестового файла

Модулем shell создали test.txt в домашней директории и проверили содержимое. После этого удалили файл модулем file.

```bash
ansible my_servers -c local -m shell -a 'echo test_file_content > "$HOME/test.txt"'
cat "$HOME/test.txt"
ansible my_servers -c local -m file -a 'path=$HOME/test.txt state=absent'
test ! -e "$HOME/test.txt"
```

Команда cat вывела "test_file_content". После удаления Ansible вернул состояние "absent", а последняя проверка подтвердила отсутствие файла.

![Проверка Ansible и команды с тестовым файлом](screenshots/part1-01-ansible-check.png)

---

# Часть 2. Установка Caddy

### Шаг 1. Подготовка роли

В файле caddy_deploy.yml указали группу my_servers, локальное подключение и роль caddy_deploy. Для установки пакетов включили повышение привилегий через `become: true`.

В tasks/main.yml роли описали установку зависимостей, подключение репозитория Caddy и установку пакета. Для репозитория указали типы deb и deb-src и отдельный ключ подписи. Ansible сохранил параметры источника в caddy-stable.sources. [Документация по установке Caddy](https://caddyserver.com/docs/install)

### Шаг 2. Запуск плейбука и проверка

Запустили плейбук и проверили установленный пакет, источник и стандартную конфигурацию.

```bash
ansible-playbook caddy_deploy.yml
dpkg-query -W caddy
apt-cache policy caddy
/usr/bin/caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
/usr/bin/caddy start --config /etc/caddy/Caddyfile --adapter caddyfile
curl -I http://127.0.0.1/
```

Установилась версия Caddy 2.11.9 из официального репозитория. Проверка конфигурации вернула "Valid configuration". Сервер ответил `HTTP 200 OK` и отдал стандартную страницу "Caddy works!".

![Установка Caddy и проверка стандартной страницы](screenshots/part2-01-caddy-install.png)

---

# Часть 3. Домен и настройка Caddyfile

### 1. Регистрация домена

В DuckDNS зарегистрировали имя carlia.duckdns.org. На исходном стенде Ubuntu добавили в файл /etc/hosts на Mac строку `127.0.0.1 carlia.duckdns.org`. Браузер подключался к локальному порту Docker с доменным именем в запросе.

![Регистрация домена в DuckDNS](screenshots/part3-01-duckdns.png)

### 2. Переменные и шаблон

В файле roles/caddy_deploy/vars/main.yml указали имя домена, корневую директорию /usr/share/caddy, путь к журналу /var/log/caddy/access.log и уровень INFO. В шаблоне Caddyfile.j2 настроили раздачу файлов и запись запросов в формате JSON.

Для HTTPS использовали DNS-01. Caddy с модулем DuckDNS добавляет проверочную DNS-запись через API сервиса. Входящие соединения от центра сертификации до контейнера для этого способа проверки не нужны. [Модуль DuckDNS для Caddy](https://github.com/caddy-dns/duckdns)

Роль подбирает сборку Caddy под архитектуру контейнера и сохраняет её в /usr/local/bin/caddy-duckdns. Токен хранится в /etc/caddy/duckdns.token с правами 0600. Роль передаёт его в переменную DUCKDNS_API_TOKEN, на которую ссылается шаблон.

### 3. Применение конфигурации

Запустили тот же плейбук с параметром настройки домена.

```bash
ansible-playbook caddy_deploy.yml -e caddy_configure_domain=true
```

Ansible проверил конфигурацию перед записью в /etc/caddy/Caddyfile. При первом запуске для домена роль остановила запущенный Caddy из пакета и запустила сборку с DuckDNS. При последующем применении конфигурации использовали `caddy reload`.

### 4. Проверка HTTPS

На исходном стенде Ubuntu открыли https://carlia.duckdns.org и увидели тестовую страницу. Выдачу сертификата Let's Encrypt для этого имени 8 декабря 2026 года подтвердили по публичному журналу сертификатов. [Запись в журнале Certificate Transparency](https://api.certspotter.com/v1/issuances?domain=carlia.duckdns.org&expand=dns_names&expand=issuer)

![Тестовая страница по HTTPS на исходном стенде](screenshots/part3-08-https.png)

При контрольном запуске в чистом Debian проверили HTTPS с временным тестовым сертификатом и доверенным корневым сертификатом, переданным в curl через `--cacert`. Запрос к домену вернул `HTTP 200` и стандартную страницу пакета Caddy. Заголовков из задания 2а в ответе ещё не было.

---

## Выполнение задания

### Задание 1. Плейбук для работы с файлом

В test_file.yml перенесли работу с файлом в четыре задачи.

1. Модулем copy создали test.txt с содержимым "test_file_content".
2. Модулем slurp прочитали файл и сравнили содержимое с исходным текстом.
3. Модулем copy записали "updated_test_file_content".
4. Модулем file удалили файл.

```bash
ansible-playbook --diff test_file.yml
test ! -e "$HOME/test.txt"
```

По выводу `--diff` проверили замену строки перед удалением. Плейбук завершился с `failed=0`. При проверке с неверным исходным текстом плейбук остановился на втором шаге.

![Создание, проверка, изменение и удаление тестового файла](screenshots/task1-01-playbook.png)

### Задание 2а. HTTP-заголовки и собственная страница

В шаблоне Caddyfile.j2 добавили блок header. Ansible скопировал собственный index.html из роли в /var/www/lab3. После применения конфигурации сервер начал отдавать эту страницу по тому же адресу.

```bash
ansible-playbook caddy_deploy.yml -e caddy_configure_domain=true -e caddy_custom_site=true
```

На исходном стенде проверили HTTPS и заголовки через curl с включённой проверкой сертификата.

```bash
curl -I --noproxy '*' \
  --resolve carlia.duckdns.org:443:127.0.0.1 \
  https://carlia.duckdns.org/
```

Сервер вернул `HTTP/2 200`. В ответе появились `Referrer-Policy` со значением "strict-origin-when-cross-origin", `X-Content-Type-Options` со значением "nosniff" и `X-Lab` со значением "lab3-ansible-caddy".

![Проверка HTTPS и добавленных заголовков на исходном стенде](screenshots/task2a-02-headers.png)

В браузере открылась собственная страница с заголовком "Hello world!".

![Собственная страница сайта на исходном стенде](screenshots/task2a-03-website.png)

После запросов просмотрели записи /var/log/caddy/access.log. В журнале сохранились метод запроса, имя хоста, статус ответа и данные TLS в формате JSON.

![Записи HTTPS-запросов в журнале доступа](screenshots/part3-09-access-log.png)

На контрольном стенде также получили `HTTP/2 200`, все три заголовка и страницу "Hello world!". В журнале подтвердили запись HTTPS-запроса с заголовком X-Lab. Повторный запуск завершился с `changed=0` и `failed=0`.
