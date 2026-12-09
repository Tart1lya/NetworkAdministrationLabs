# Администрирование компьютерных сетей

Командный репозиторий лабораторных работ по дисциплине "Администрирование компьютерных сетей" в Университете ИТМО.

## Команда

| Участник | Группа |
| --- | --- |
| Артемов Илья | К3341 |
| Иванова Аайа | К3341 |

Преподаватель: Самохин Никита Юрьевич.

## Лабораторные работы

| № | Работа | Статус | Где лежит |
| --- | --- | --- | --- |
| 1 | HA Postgres Cluster. Развёртывание кластера PostgreSQL, проверка репликации и переключения лидера через HAProxy | Отчёт готов | [lab1/report.md](lab1/report.md) |
| 2 | Loki + Zabbix + Grafana. Сбор логов и мониторинг Nextcloud с двумя дашбордами в Grafana | Отчёт готов | [lab2/report.md](lab2/report.md) |
| 3 | Ansible + Caddy. Установка веб-сервера, настройка домена DuckDNS и HTTPS, развёртывание собственной страницы | Отчёт готов | [lab3/report.md](lab3/report.md) |

## Состав репозитория

| Файл | Описание |
| --- | --- |
| [lab1/report.md](lab1/report.md) | Отчёт по трём частям лабораторной работы и ответы на дополнительные вопросы |
| [lab1/Dockerfile](lab1/Dockerfile) | Сборка образа PostgreSQL 15 с Patroni |
| [lab1/docker-compose.yml](lab1/docker-compose.yml) | Запуск двух нод PostgreSQL, ZooKeeper и HAProxy |
| [lab1/postgres0.yml](lab1/postgres0.yml), [lab1/postgres1.yml](lab1/postgres1.yml) | Конфигурации Patroni для обеих нод |
| [lab1/haproxy.cfg](lab1/haproxy.cfg) | Настройка подключения к текущему лидеру и страницы статистики HAProxy |
| [lab1/screenshots/](lab1/screenshots/) | Скриншоты развёртывания, проверки репликации и переключения лидера |
| [lab2/report.md](lab2/report.md) | Отчёт по логированию, мониторингу и визуализации, выполнение задания и ответы на вопросы |
| [lab2/docker-compose.yml](lab2/docker-compose.yml) | Запуск Nextcloud, Loki, Promtail, Grafana, Zabbix и PostgreSQL для Zabbix |
| [lab2/promtail_config.yml](lab2/promtail_config.yml) | Чтение журнала Nextcloud и отправка записей в Loki |
| [lab2/template.yml](lab2/template.yml) | Шаблон Zabbix для проверки состояния Nextcloud и срабатывания триггера в режиме обслуживания |
| [lab2/grafana/provisioning/](lab2/grafana/provisioning/) | Настройка плагина Zabbix, источников данных и загрузки дашбордов |
| [lab2/grafana/dashboards/](lab2/grafana/dashboards/) | Дашборды состояния Nextcloud и таблицы логов |
| [lab2/screenshots/](lab2/screenshots/) | Скриншоты запуска стенда, проверки мониторинга, запросов и дашбордов |
| [lab3/report.md](lab3/report.md) | Отчёт по трём частям лабораторной работы и заданиям 1 и 2а |
| [lab3/ansible.cfg](lab3/ansible.cfg), [lab3/inventory/hosts](lab3/inventory/hosts) | Настройки Ansible и список хостов |
| [lab3/caddy_deploy.yml](lab3/caddy_deploy.yml) | Установка Caddy и применение конфигурации веб-сервера |
| [lab3/caddy_part3.yml](lab3/caddy_part3.yml) | Запуск настройки домена и развёртывания собственной страницы с HTTP-заголовками |
| [lab3/roles/caddy_deploy/](lab3/roles/caddy_deploy/) | Задачи роли Caddy, переменные, шаблон Caddyfile и собственная страница |
| [lab3/test_file.yml](lab3/test_file.yml) | Создание, проверка, изменение и удаление тестового файла |
| [lab3/screenshots/](lab3/screenshots/) | Скриншоты проверок Ansible, Caddy, HTTPS и заданий |
