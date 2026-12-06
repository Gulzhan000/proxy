# Reverse proxy и балансировка нагрузки

Лабораторная работа. Выполнила: Гулжан Ашуубаева.

## Что находится в папке

- `docker-compose.yml` — восемь сервисов стенда.
- `html/index.html` — статическая страница.
- `nginx/default.conf` — итоговая конфигурация nginx с прокси и кэшем.
- `haproxy/haproxy.cfg` — балансировка, проверки здоровья и статистика HAProxy.
- `caddy/Caddyfile` — итоговая конфигурация Caddy с алгоритмом random.
- `configs/` — конфигурации nginx для отдельных этапов, включая намеренную ошибку.
- `REPORT.md` — редактируемый отчёт с выводом команд и ответами.
- `REPORT.docx` — отчёт в формате Word для чтения, редактирования и сдачи.
- `evidence/` — полные журналы выполнения.
- `screenshots/` — снимки nginx, HAProxy и Traefik.

## Запуск

Нужны Docker с Compose и Git Bash, WSL, Linux или macOS. Из папки проекта:

```bash
docker compose pull
docker compose up -d app1 app2 app3
docker compose up -d --scale web=1 nginx haproxy traefik web caddy
docker compose ps
```

Сначала запускаются бэкенды, чтобы nginx мог разрешить их имена. В исходном Compose для web указаны три копии, как в задании; команда выше оставляет одну копию — это состояние после задания 7.

| Адрес | Что открыть |
| --- | --- |
| http://localhost:8080/ | Статическая страница nginx |
| http://localhost:8080/hello | Ответ nginx со временем |
| http://localhost:8080/app/test | Проксирование и балансировка nginx |
| http://localhost:8080/cached/ | Кэш nginx |
| http://localhost:8081/ | Балансировка HAProxy |
| http://localhost:8404/ | Статистика HAProxy |
| http://localhost:8082/ | Балансировка Traefik |
| http://localhost:8090/dashboard/#/http/services/web@docker | Сервис web в dashboard |
| http://localhost:8083/ | Балансировка Caddy |

Порты опубликованы только на 127.0.0.1. app1, app2, app3 и web не имеют опубликованных портов.

## Основные проверки

```bash
curl -I http://localhost:8080/
curl -I http://localhost:8080/nope.html
curl http://localhost:8080/hello
curl http://localhost:8080/app/test
for i in $(seq 6); do curl -s localhost:8080/app/ | grep Name; done
for i in $(seq 5); do curl -s -D - localhost:8080/cached/ | grep -E "X-Cache-Status|Name"; done
curl -sI localhost:8083
```

После редактирования конфигурации nginx:

```bash
docker compose exec nginx nginx -t
docker compose exec nginx nginx -s reload
```

Для повторения этапа можно скопировать нужный файл из `configs/` в `nginx/default.conf`. Пример проверки лимита:

```bash
cp configs/05-rate.conf nginx/default.conf
docker compose exec nginx nginx -t
docker compose exec nginx nginx -s reload
for i in $(seq 10); do curl -s -o /dev/null -w "%{http_code} " localhost:8080/app/; done; echo
cp configs/05-cache.conf nginx/default.conf
docker compose exec nginx nginx -t
docker compose exec nginx nginx -s reload
```

Чтобы повторить масштабирование Traefik:

```bash
docker compose up -d --scale web=5
for i in $(seq 10); do curl -s localhost:8082 | grep Hostname; done | sort | uniq -c
docker compose up -d --scale web=1
```

## Дополнения к конфигурациям из задания

В upstream nginx добавлена `zone backend 64k`, чтобы worker-процессы использовали общее состояние балансировки. `proxy_connect_timeout 2s` сокращает ожидание в опыте с остановленными серверами. В Caddy явно добавлен `header >Server Caddy`: в текущем образе без него ответ содержал Via, но не Server. Подробности и исходные результаты записаны в отчёте.

После всех опытов app1, app2 и app3 запущены. `ip_hash` и ограничение запросов в `/app/` удалены. Кэш `/cached/` оставлен включённым, Caddy использует random, web работает в одной копии.

Остановить стенд:

```bash
docker compose down
```
