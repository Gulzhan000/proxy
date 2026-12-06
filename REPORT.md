# Reverse proxy и балансировка нагрузки

Выполнила: Гулжан Ашуубаева. Дата: 7 декабря 2026 года.

Собрала стенд из трёх бэкендов и четырёх прокси. Проверила раздачу файлов, reload, передачу заголовков, балансировку, отказы, кэш, ограничение запросов и масштабирование контейнеров. В отчёте приведены реальные результаты проверок и ответы на вопросы.

## Подготовка стенда

Работала в Git Bash на Windows с Docker Desktop и WSL2. Использованы Docker Engine 29.9.2 и Docker Compose v5.6.1. Время внутри контейнеров указано в UTC, поэтому в логах стоит 6 декабря; местная дата выполнения в Бишкеке — 7 декабря.

```text
$ docker compose config --services
web
app1
app2
app3
caddy
haproxy
nginx
traefik
```

Получилось 8 сервисов. Приложения app1, app2 и app3 доступны только внутри сети Docker. Порты прокси и dashboard опубликованы на 127.0.0.1.

В nginx добавила zone backend 64k: состояние балансировки общее для нескольких worker-процессов. Без общей зоны в короткой серии все новые соединения попадали на app1. Также задала proxy_connect_timeout 2s для проверки остановленных серверов. Эти два дополнения не меняют алгоритм балансировки.

## Задание 1 Nginx как веб-сервер

Запустила nginx с каталогом html, смонтированным в контейнер. Главная страница открылась, несуществующий файл вернул 404. После изменения index.html новый текст появился без перезапуска.

```text
$ curl -I http://localhost:8080
HTTP/1.1 200 OK
Server: nginx/1.27.5
Date: Sun, 06 Dec 2026 18:47:42 GMT
Content-Type: text/html
Content-Length: 211
Last-Modified: Sun, 06 Dec 2026 18:44:56 GMT
Connection: keep-alive
ETag: "6b15ad28-d3"
Accept-Ranges: bytes
```

```text
$ curl -I http://localhost:8080/nope.html
HTTP/1.1 404 Not Found
Server: nginx/1.27.5
Date: Sun, 06 Dec 2026 18:47:43 GMT
Content-Type: text/html
Content-Length: 153
Connection: keep-alive
```

```text
$ docker compose logs nginx
nginx-1  | 172.18.0.1 - - [06/Dec/2026:18:47:42 +0000] "HEAD / HTTP/1.1" 200 0 "-" "curl/8.21.0" "-"
nginx-1  | 172.18.0.1 - - [06/Dec/2026:18:47:43 +0000] "HEAD /nope.html HTTP/1.1" 404 0 "-" "curl/8.21.0" "-"
```

Обновлённую страницу также открыла и проверила в браузере. Снимок сохранён в screenshots/nginx-page.png.

**Какие поля есть в строке access log?**

В строке записаны адрес клиента, два поля с дефисами, время, строка запроса, код ответа, число переданных байтов, Referer, User-Agent и X-Forwarded-For. Поля разобраны в таблице ниже.

| Поле | Что означает |
| --- | --- |
| $remote_addr | Адрес клиента для nginx; в стенде это адрес шлюза Docker. |
| Первый дефис | Постоянный разделитель в стандартном формате лога. |
| $remote_user | Имя пользователя HTTP-авторизации; «-», если авторизации нет. |
| [$time_local] | Дата, время и часовой пояс сервера. |
| $request | Метод, путь и версия HTTP, например HEAD / HTTP/1.1. |
| $status | Код ответа, здесь 200 или 404. |
| $body_bytes_sent | Размер отправленного тела ответа без заголовков; у HEAD тела нет. |
| $http_referer | Адрес предыдущей страницы; «-», если не передан. |
| $http_user_agent | Клиентская программа, например curl/8.21.0. |
| $http_x_forwarded_for | Входной заголовок X-Forwarded-For; у прямого запроса отсутствует. |

**Почему index.html изменился без перезапуска nginx?**

Файл подключён через bind mount. После изменения файла на компьютере nginx читает обновлённое содержимое из того же каталога; конфигурация сервера не менялась.

## Задание 2 Проверка конфигурации и reload

Добавила location /hello, проверила конфигурацию и выполнила reload. Затем намеренно убрала точку с запятой после charset utf-8. Проверка и попытка reload сообщили об ошибке, но уже работающая страница продолжила отвечать. После исправления проверка снова прошла.

```text
$ docker compose exec nginx nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

```text
$ docker compose exec nginx nginx -s reload
2026/12/06 18:47:45 [notice] 43#43: signal process started
```

```text
$ curl http://localhost:8080/hello
Привет от nginx! Время сервера: 06/Dec/2026:18:47:46 +0000
```

```text
$ docker compose exec nginx nginx -t # конфигурация с ошибкой
2026/12/06 18:47:46 [emerg] 65#65: invalid number of arguments in "charset" directive in /etc/nginx/conf.d/default.conf:14
nginx: [emerg] invalid number of arguments in "charset" directive in /etc/nginx/conf.d/default.conf:14
nginx: configuration file /etc/nginx/nginx.conf test failed
```

```text
$ docker compose exec nginx nginx -s reload # конфигурация с ошибкой
2026/12/06 18:47:47 [emerg] 71#71: invalid number of arguments in "charset" directive in /etc/nginx/conf.d/default.conf:14
nginx: [emerg] invalid number of arguments in "charset" directive in /etc/nginx/conf.d/default.conf:14
```

```text
$ curl -i http://localhost:8080/ # пока файл конфигурации неверный
HTTP/1.1 200 OK
Server: nginx/1.27.5
Date: Sun, 06 Dec 2026 18:47:47 GMT
Content-Type: text/html
Content-Length: 254
Last-Modified: Sun, 06 Dec 2026 18:47:43 GMT
Connection: keep-alive
ETag: "6b15adcf-fe"
Accept-Ranges: bytes

<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="utf-8">
  <title>Лабораторная работа</title>
</head>
<body>
  <h1>Привет! Страница nginx обновлена — Гулжан Ашуубаева</h1>
</body>
</html>
```

**Работал ли сайт, пока в конфигурации была ошибка?**

Да, сайт вернул 200. nginx не смог применить новый файл и продолжил использовать последнюю успешно загруженную конфигурацию.

**Чем reload отличается от restart?**

reload перечитывает конфигурацию и запускает новых worker-процессов, давая старым завершить текущие запросы. restart останавливает и заново запускает процесс сервера; во время остановки запросы могут не обслуживаться.

## Задание 3 Reverse proxy

Запустила app1 без публикации порта на компьютере. Из nginx приложение доступно по имени app1 во внутренней сети Docker.

```text
$ docker compose ps
NAME                IMAGE               COMMAND                  SERVICE   CREATED              STATUS                  PORTS
proxy-lab-app1-1    traefik/whoami      "/whoami"                app1      1 second ago         Up Less than a second   80/tcp
proxy-lab-nginx-1   nginx:1.27-alpine   "/docker-entrypoint.…"   nginx     About a minute ago   Up About a minute       127.0.0.1:8080->80/tcp
```

```text
$ docker compose exec nginx wget -qO- http://app1
Name: app1
Hostname: 843637f14060
IP: 127.0.0.1
IP: ::1
IP: 172.18.0.3
RemoteAddr: 172.18.0.2:39442
GET / HTTP/1.1
Host: app1
User-Agent: Wget
Accept: */*
Connection: close
```

Со слешем в proxy_pass и с заголовками. Ниже выделены ключевые поля ответа whoami.

```text
$ curl http://localhost:8080/app/test
Name: app1
RemoteAddr: 172.18.0.2:39454
GET /test HTTP/1.1
Host: localhost
X-Forwarded-For: 172.18.0.1
X-Real-Ip: 172.18.0.1
```

Без завершающего слеша в proxy_pass. Ниже выделены ключевые поля ответа whoami.

```text
$ curl http://localhost:8080/app/test
Name: app1
RemoteAddr: 172.18.0.2:39464
GET /app/test HTTP/1.1
Host: localhost
X-Forwarded-For: 172.18.0.1
X-Real-Ip: 172.18.0.1
```

Со слешем, но без трёх proxy_set_header. Ниже выделены ключевые поля ответа whoami.

```text
$ curl http://localhost:8080/app/test
Name: app1
RemoteAddr: 172.18.0.2:39472
GET /test HTTP/1.1
Host: app1
```

**Почему app1 недоступен из браузера напрямую?**

У app1 нет ports в Compose: порт 80 не опубликован на компьютере. nginx подключён к той же сети Docker, поэтому обращается к app1:80 и передаёт ответ клиенту.

**Как меняется путь со слешем и без него?**

При proxy_pass http://app1:80/; приложение получило GET /test. Без завершающего слеша оно получило GET /app/test. Если proxy_pass содержит URI, совпавшая часть location заменяется этим URI; без URI сохраняется исходный путь запроса.

**Что изменилось без proxy_set_header и чем это опасно?**

Host стал app1 вместо localhost; X-Real-Ip и X-Forwarded-For пропали. RemoteAddr остался адресом nginx, потому что соединение с приложением устанавливает прокси. Без переданных заголовков приложение теряет исходные сведения о клиенте; для достоверных логов нужно также доверять этим заголовкам только от своего прокси.

## Задание 4 Балансировка и отказоустойчивость

Добавила три сервера в upstream backend. После включения общей зоны для worker-процессов получила чередование app1, app2 и app3. Затем проверила вес app1, остановку одного и всех серверов, а также ip_hash.

```text
$ for i in $(seq 6); do curl -s localhost:8080/app/ | grep Name; done
Name: app1
Name: app2
Name: app3
Name: app1
Name: app2
Name: app3
```

```text
$ for i in $(seq 10); do curl -s localhost:8080/app/ | grep Name; done | sort | uniq -c
6 Name: app1
      2 Name: app2
      2 Name: app3
```

```text
$ docker compose stop app2; затем 6 запросов с выводом HTTP-кода
200 200 200 200 200 200
```

```text
$ docker inspect # адреса перед дополнительной остановкой app2
/proxy-lab-app1-1 172.18.0.5
/proxy-lab-app2-1 172.18.0.4
/proxy-lab-app3-1 172.18.0.3
```

```text
$ docker compose logs nginx # ошибка подключения к app2
nginx-1  | 2026/12/06 18:59:13 [error] 681#681: *168 upstream timed out (110: Operation timed out) while connecting to upstream, client: 172.18.0.1, server: _, request: "GET /app/ HTTP/1.1", upstream: "http://172.18.0.4:80/", host: "localhost:8080"
```

```text
$ docker compose stop app1 app3; curl -i localhost:8080/app/
HTTP/1.1 502 Bad Gateway
Server: nginx/1.27.5
Date: Sun, 06 Dec 2026 18:52:13 GMT
Content-Type: text/html
Content-Length: 157
Connection: keep-alive

<html>
<head><title>502 Bad Gateway</title></head>
<body>
<center><h1>502 Bad Gateway</h1></center>
<hr><center>nginx/1.27.5</center>
</body>
</html>
```

```text
$ for i in $(seq 6); do curl -s localhost:8080/app/ | grep Name; done # ip_hash
Name: app1
Name: app1
Name: app1
Name: app1
Name: app1
Name: app1
```

**Какой алгоритм работает по умолчанию?**

Round Robin. В серии из шести запросов app1, app2 и app3 ответили по два раза по очереди. При весах 3:1:1 десять ответов распределились как 6:2:2.

**Почему при остановке app2 пользователи не получили ошибок?**

nginx обнаружил ошибку подключения и повторил запрос к доступному серверу. Остальные бэкенды работали, поэтому все шесть запросов завершились кодом 200.

**Что означает ответ после остановки всех серверов?**

502 Bad Gateway: nginx доступен клиенту, но не может получить корректный ответ ни от одного бэкенда.

**Почему ip_hash направил все запросы одному серверу?**

Все запросы приходили с одного адреса клиента, поэтому хэш выбирал один сервер. Это может помочь приложению с локальными сессиями, но создаёт перекос нагрузки, особенно если много клиентов выходят через общий NAT.

**Почему после перезапуска контейнера иногда нужен reload nginx?**

Контейнер может получить новый IP, а в данном upstream имена разрешаются при загрузке конфигурации. reload позволяет nginx заново разрешить имена. Динамический DNS с resolver и resolve здесь не настраивался.

## Задание 5 Кэш и ограничение запросов

Включила proxy_cache для /cached/ на 30 секунд. Первый запрос получил ответ от бэкенда, следующие — из кэша. После ожидания больше 35 секунд запись стала просроченной и была обновлена.

```text
$ for i in $(seq 5); do curl -s -D - localhost:8080/cached/ | grep -E "X-Cache-Status|Name"; done
X-Cache-Status: MISS
Name: app1
X-Cache-Status: HIT
Name: app1
X-Cache-Status: HIT
Name: app1
X-Cache-Status: HIT
Name: app1
X-Cache-Status: HIT
Name: app1
```

```text
$ та же команда после ожидания больше 35 секунд
X-Cache-Status: EXPIRED
Name: app1
X-Cache-Status: HIT
Name: app1
X-Cache-Status: HIT
Name: app1
X-Cache-Status: HIT
Name: app1
X-Cache-Status: HIT
Name: app1
```

```text
$ for i in $(seq 10); do curl -s -o /dev/null -w "%{http_code} " localhost:8080/app/; done; echo
200 200 200 200 200 200 200 429 200 200
```

```text
$ docker compose logs nginx # ограничение запросов
nginx-1  | 2026/12/06 18:51:49 [error] 435#435: *100 limiting requests, excess: 3.066 by zone "perip", client: 172.18.0.1, server: _, request: "GET /app/ HTTP/1.1", host: "localhost:8080"
```

После проверки удалила limit_req и limit_req_status из location /app/ и применила конфигурацию. Пример с включённым ограничением сохранён в configs/05-rate.conf.

**Что означают MISS, HIT и EXPIRED?**

MISS — подходящей записи нет, запрос отправлен бэкенду. HIT — ответ получен из свежей записи кэша. EXPIRED — запись есть, но срок её действия закончился, поэтому ответ запрошен заново.

**Почему закэшированные ответы пришли от одного сервера?**

Кэш сохранил первый ответ app1. При HIT nginx возвращал этот же сохранённый ответ, не выполняя новое распределение запросов между бэкендами.

**Сколько запросов прошло и как это связано с rate и burst?**

В последовательном цикле прошло 9 запросов, 1 получил 429. rate=2r/s задаёт скорость восстановления лимита, burst=3 позволяет краткий избыток. При пустом лимитере мгновенно могут пройти примерно четыре запроса: один обычный и три сверх лимита. В Git Bash отдельные процессы curl запускались с задержкой, поэтому лимит успевал восстанавливаться и число 200 оказалось больше четырёх.

**Какие страницы нельзя кэшировать общим кэшем?**

Личный кабинет, персональные данные и другие ответы, зависящие от пользователя, нельзя бездумно помещать в общий кэш: чужой клиент может получить сохранённый ответ. Нужно учитывать авторизацию, cookies, Cache-Control и состав ключа кэша.

## Задание 6 HAProxy

Настроила frontend, backend с roundrobin, DNS Docker и активный GET /health. Все бэкенды отвечали 200 на проверку здоровья; менять /health на / не потребовалось. В стартовом логе нет ALERT.

```text
$ for i in $(seq 6); do curl -s localhost:8081 | grep Name; done
Name: app3
Name: app1
Name: app2
Name: app3
Name: app1
Name: app2
```

![До остановки: app1, app2 и app3 в состоянии UP](screenshots/haproxy-before.png)

```text
$ docker compose stop app3; затем 6 запросов
Name: app1
Name: app2
Name: app1
Name: app2
Name: app1
Name: app2
```

![После остановки: app3 в состоянии DOWN, app1 и app2 продолжают работу](screenshots/haproxy-after.png)

| После команды stop | Статус app3 | Результат проверки | Длительность |
| --- | --- | --- | --- |
| 1 с | UP | L7OK | 1 мс |
| 2 с | UP | * L7OK | 1 мс |
| 4 с | UP 1/2 | L4TOUT | 2001 мс |
| 5 с | UP 1/2 | L4TOUT | 2001 мс |
| 7 с | UP 1/2 | * L4TOUT | 2001 мс |
| 8 с | DOWN | L4TOUT | 2000 мс |
| 9 с | DOWN | * L4TOUT | 2000 мс |

```text
$ docker compose logs haproxy # смена состояния app3
haproxy-1  | Server apps/app3 is DOWN, reason: Layer4 timeout, check duration: 2000ms. 2 active and 0 backup servers left. 0 sessions active, 0 requeued, 0 remaining in queue.
haproxy-1  | Server apps/app3 ('app3') is UP/READY (resolves again).
```

После запуска app3 итоговая CSV-статистика снова показала UP. Ни контейнер HAProxy, ни его конфигурация для восстановления не перезапускались.

**Что означают frontend и backend?**

frontend принимает соединения клиентов и выбирает, куда их передать. backend описывает пул серверов, алгоритм распределения и проверки здоровья.

**Через сколько секунд HAProxy исключил app3?**

В повторной проверке первый DOWN зафиксирован через 8 с после команды stop. inter=2s задаёт интервал, fall=2 требует две неудачи. Это не обещание ровно четырёх секунд: есть фаза начала проверки, ожидание TCP-тайм-аута и дискретность опроса. В CSV видны две ошибки L4TOUT длительностью около 2000 мс.

**Чем активная проверка отличается от пассивной?**

HAProxy сам периодически отправляет GET /health, даже без пользовательских запросов. nginx в задании 4 узнавал о сбое по ошибке реального запроса к остановленному серверу.

**Почему HAProxy вернул app3 без перезапуска?**

Он продолжает проверки и использует настроенный DNS-resolver Docker. После успешных проверок и обновления адреса сервер снова становится доступным. В нашей конфигурации nginx адреса upstream не обновляются таким способом.

Если долго держать контейнер остановленным, Docker DNS перестаёт возвращать его адрес и HAProxy может показать MAINT с причиной resolution. В первые десять секунд эксперимента CSV и снимок зафиксировали именно переход в DOWN.

## Задание 7 Traefik

Traefik использовал Docker provider и метки сервиса web. Образ traefik:v3.6 запустился как версия 3.6.25; ошибки о слишком старой версии клиента Docker не было.

```text
$ docker compose up -d traefik web; затем 6 запросов к localhost:8082
Hostname: 5c41b7fa830d
Hostname: 9aef6963d5b6
Hostname: a79ad48a0593
Hostname: 9aef6963d5b6
Hostname: a79ad48a0593
Hostname: 5c41b7fa830d
```

```text
$ docker compose up -d --scale web=5 # фрагмент
Container proxy-lab-web-1 Running
 Container proxy-lab-web-2 Running
 Container proxy-lab-web-3 Running
 Container proxy-lab-web-5 Started
 Container proxy-lab-web-4 Started
```

```text
$ for i in $(seq 10); do curl -s localhost:8082 | grep Hostname; done | sort | uniq -c
2 Hostname: 5c41b7fa830d
      2 Hostname: 8336f1c5edce
      2 Hostname: 9aef6963d5b6
      2 Hostname: 9ed682b00871
      2 Hostname: a79ad48a0593
```

![В web@docker видны пять адресов бэкендов](screenshots/traefik-five.png)

```text
$ docker compose up -d --scale web=1 # фрагмент
Container proxy-lab-web-1 Running
 Container proxy-lab-web-4 Removed
 Container proxy-lab-web-2 Removed
 Container proxy-lab-web-3 Removed
 Container proxy-lab-web-5 Removed
```

```text
$ 6 запросов после уменьшения числа копий
Hostname: 5c41b7fa830d
Hostname: 5c41b7fa830d
Hostname: 5c41b7fa830d
Hostname: 5c41b7fa830d
Hostname: 5c41b7fa830d
Hostname: 5c41b7fa830d
```

![После масштабирования в web@docker остался один адрес](screenshots/traefik-one.png)

**Откуда Traefik узнал адреса контейнеров?**

Из Docker API через docker.sock. Метки описали router, entrypoint и порт 80 приложения, а Docker provider нашёл адреса запущенных контейнеров.

**Нужно ли менять конфигурацию при масштабировании?**

Нет. При переходе 3 → 5 → 1 конфигурация Traefik и метки не менялись. Для статического upstream nginx новый сервер нужно было бы добавить в список и применить конфигурацию.

**Почему docker.sock считается риском?**

Docker API даёт широкие возможности управления контейнерами и может позволить воздействовать на компьютер. Mount с :ro не делает сам API только для чтения: это ограничение файлового монтирования, а не список разрешённых API-запросов.

## Задание 8 Caddy

Настроила три upstream с round_robin, проверила ответы и затем заменила алгоритм на random. Применение через caddy reload прошло без перезапуска контейнера.

```text
$ for i in $(seq 6); do curl -s localhost:8083 | grep Name; done # round_robin
Name: app3
Name: app1
Name: app2
Name: app3
Name: app1
Name: app2
```

В текущем caddy:2 (версия 2.11.9) исходный ответ содержал Via: 1.1 Caddy без Server. Для проверки заголовка из задания добавила header >Server Caddy. Префикс > применяет заголовок при отправке ответа, после обработки reverse_proxy.

```text
$ curl -sI localhost:8083 # после явного задания Server
HTTP/1.1 200 OK
Content-Length: 284
Content-Type: text/plain; charset=utf-8
Date: Sun, 06 Dec 2026 19:01:25 GMT
Server: Caddy
Via: 1.1 Caddy
```

```text
$ docker compose exec -w /etc/caddy caddy caddy reload
{"level":"info","ts":1796583477.809015,"msg":"using adjacent Caddyfile"}
{"level":"info","ts":1796583477.8098304,"msg":"adapted config to JSON","adapter":"caddyfile"}
{"level":"warn","ts":1796583477.8098767,"msg":"Caddyfile input is not formatted; run 'caddy fmt --overwrite' to fix inconsistencies","adapter":"caddyfile","file":"Caddyfile","line":2}
```

```text
$ for i in $(seq 6); do curl -s localhost:8083 | grep Name; done # random
Name: app1
Name: app1
Name: app3
Name: app1
Name: app3
Name: app2
```

**Сколько строк конфигурации понадобилось?**

При подсчёте всех непустых строк используемых файлов: nginx на этапе балансировки — 27, HAProxy — 27, Caddy — 6. Это не только число upstream: nginx включает статическую страницу, /hello и заголовки, HAProxy — DNS, тайм-ауты и статистику. У Caddy одна дополнительная строка задаёт Server.

**Что будет, если вместо :80 указать настоящий домен?**

Caddy обычно включит автоматический HTTPS: попробует получить и обновлять сертификат и перенаправлять HTTP на HTTPS. Домен должен указывать на сервер; для стандартной проверки сертификата нужны доступные извне порты 80/443. В локальном стенде опубликован только HTTP-порт 8083, поэтому одной замены имени недостаточно для публичного HTTPS.

## Задание 9 Сравнение инструментов

| Критерий | nginx | HAProxy | Traefik | Caddy |
| --- | --- | --- | --- | --- |
| Статические файлы | Да | Не как обычный файловый веб-сервер | Нет встроенной раздачи каталога | Да, через file_server |
| Алгоритм по умолчанию | Round Robin | Round Robin; в стенде задан явно | Weighted Round Robin | Random; сначала явно задан round_robin |
| Обнаружение сбоя в стенде | Ошибка реального запроса, пассивная проверка | Активный GET /health и DNS Docker | Изменения контейнеров через Docker API; HTTP-check не задан | Ошибка обращения; отдельные health checks в стенде не включены |
| Добавление сервера | Правка upstream и reload | Правка списка server и reload; IP обновляет resolver | При scale web правка не нужна | Правка списка upstream и reload |
| Строки настройки | 27 в файле этапа 4 | 27 в haproxy.cfg | 5 labels + 4 параметра запуска; без YAML-обвязки | 6 в Caddyfile |
| Статистика | Полного dashboard в стенде нет | Страница stats на 8404 | Dashboard на 8090 | Готового dashboard в стенде нет |
| Для какой задачи выбрала бы | Статика, API, кэш и ограничения | Балансировка с подробными проверками и статистикой | Контейнеры с частым масштабированием | Небольшой сайт или прокси с простым конфигом и HTTPS |

Для статического сайта с кэшем я бы выбрала nginx. Для контроля здоровья и статистики — HAProxy. Для контейнеров, число которых часто меняется, удобнее Traefik. Caddy подошёл бы для небольшого сервиса, где важны короткий конфиг и автоматический HTTPS.

## Итоговая проверка

Конфигурации nginx, HAProxy и Caddy прошли проверку. Все четыре HTTP-входа отвечают 200. app1, app2 и app3 восстановлены; web после задания 7 оставлен в одной копии. Ограничение запросов в /app/ снято, ip_hash удалён. Кэш /cached/ сохранён, в Caddy оставлен random.

```text
$ docker compose exec -T nginx nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

```text
$ docker compose exec -T haproxy haproxy -c -f /usr/local/etc/haproxy/haproxy.cfg

```

```text
$ docker compose exec -T caddy caddy validate --config /etc/caddy/Caddyfile
Valid configuration
```

```text
$ curl -sI localhost:8080
HTTP/1.1 200 OK
Server: nginx/1.27.5
```

```text
$ curl -sI localhost:8081
HTTP/1.1 200 OK
```

```text
$ curl -sI localhost:8082
HTTP/1.1 200 OK
```

```text
$ curl -sI localhost:8083
HTTP/1.1 200 OK
Server: Caddy
Via: 1.1 Caddy
```

Полные исходные журналы находятся в evidence/. Снимки экранов — в screenshots/. Команды запуска и адреса всех сервисов указаны в README.md.

## Справочные страницы

[nginx: upstream и балансировка](https://nginx.org/en/docs/http/ngx_http_upstream_module.html)

[HAProxy: документация](https://www.haproxy.com/documentation/)

[Traefik: Docker provider](https://doc.traefik.io/traefik/providers/docker/)

[Caddy: reverse_proxy](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy)

[Caddy: заголовки ответа](https://caddyserver.com/docs/caddyfile/directives/header)

[Caddy: автоматический HTTPS](https://caddyserver.com/docs/automatic-https)
