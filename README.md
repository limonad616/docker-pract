# Практическая работа: Docker, Docker Compose, Registry и Portainer

**Выполнил:** *Серга Никита* 
**Группа:** *ИС-24* 




## Задача 1. Создание и публикация собственного Docker-образа

### Цель

Собрать образ на основе `nginx:1.21.1`, заменить стандартную стартовую страницу и опубликовать образ в Docker Hub.

### Файл `index.html`

```html
<html>
<head>Hey, ZGU!</head>
<body>
<p>I will be IT Engineer!</p>
</body>
</html>
```

### Dockerfile

```dockerfile
FROM nginx:1.21.1
COPY index.html /usr/share/nginx/html/index.html
```

### Выполнение

1. Создан публичный репозиторий `custom-nginx` в Docker Hub.
2. Создан `Dockerfile`, основанный на `nginx:1.21.1`.
3. Файл `index.html` скопирован в каталог `/usr/share/nginx/html/`.
4. Собран образ с тегом `1.0.0` и отправлен в Docker Hub.

Пример команд:

```bash
docker build -t edinorog616/custom-nginx:1.0.0 .
docker push edinorog616/custom-nginx:1.0.0
```

**Результат:** образ опубликован в Docker Hub.

Ссылка: https://hub.docker.com/edinorog616/custom-nginx/general

### Скриншоты

!\[Сборка образа](assets/image4.png)

!\[Публикация образа](assets/image5.png)

!\[Репозиторий Docker Hub](assets/image17.png)

\---

## Задача 2. Запуск контейнера и проверка доступности веб-страницы

### Выполнение

Контейнер запущен в фоновом режиме с именем `SNY-custom-nginx-t2`, затем переименован в `custom-nginx-t2`. Порт хоста `127.0.0.1:8080` опубликован на порт `80` контейнера.

Пример корректной команды запуска:

```bash
docker run -d --name SNY-custom-nginx-t2 \\\\
  -p 127.0.0.1:8080:80 \\\\
  edinorog616/custom-nginx:1.0.0

docker rename SNY-custom-nginx-t2 custom-nginx-t2
```

Для проверки использовались команды:

```bash
date +"%d-%m-%Y %T.%N %Z"
sleep 0.150
docker ps
ss -tlpn | grep 127.0.0.1:8080
docker logs custom-nginx-t2 -n1
docker exec -it custom-nginx-t2 base64 /usr/share/nginx/html/index.html
curl http://127.0.0.1:8080
```

**Результат:** контейнер работает, порт хоста `127.0.0.1:8080` опубликован, а изменённая HTML-страница доступна через `curl`.

### Скриншоты

!\[Проверка контейнера и команды запуска](assets/image6.png)

!\[Список контейнеров и проверка порта](assets/image7.png)

!\[Проверка даты, docker ps, логов и Base64](assets/image8.png)

!\[Ответ curl с HTML-страницей](assets/image9.png)

\---

## Задача 3. Подключение к контейнеру, изменение конфигурации Nginx и удаление контейнера

### Подключение через docker attach и остановка

Для подключения к стандартным потокам основного процесса контейнера использована команда:

```bash
docker attach custom-nginx-t2
```

После нажатия `Ctrl+C` контейнер остановился. Это произошло потому, что `Ctrl+C` в подключённом терминале отправляет сигнал прерывания `SIGINT` основному процессу контейнера. Когда основной процесс завершается, Docker останавливает контейнер.

Состояние проверено командой:

```bash
docker ps -a
```

### Изменение порта Nginx внутри контейнера

Контейнер был запущен повторно, после чего выполнен вход в интерактивную оболочку:

```bash
docker start custom-nginx-t2
docker exec -it custom-nginx-t2 bash
```

В контейнере установлен текстовый редактор и изменён файл `/etc/nginx/conf.d/default.conf`: директива `listen 80` заменена на `listen 81`.

После проверки конфигурации выполнена перезагрузка Nginx:

```bash
nginx -t
nginx -s reload
curl http://127.0.0.1:80
curl http://127.0.0.1:81
exit
```

**Результат внутри контейнера:** Nginx перестал принимать соединения на порту 80 и стал принимать их на порту 81.

### Почему после этого перестал работать curl на хосте

Изначально Docker опубликовал порт хоста `127.0.0.1:8080` на порт контейнера `80` (сопоставление `8080:80`). После изменения конфигурации Nginx стал слушать порт `81`, но правило публикации Docker осталось прежним и продолжило направлять запросы на порт `80`.

Поэтому запрос:

```bash
curl http://127.0.0.1:8080
```

не достигал Nginx. Для согласования портов требовалось бы опубликовать порт контейнера 81, например `8080:81`. В рамках обязательной части задания конфигурация Docker не изменялась.

### Удаление работающего контейнера

Контейнер удалён принудительно, без отдельной предварительной остановки:

```bash
docker rm -f custom-nginx-t2
```

### Скриншоты

!\[Вывод docker attach и остановка контейнера](assets/image10.png)

!\[Изменение конфигурации и nginx reload](assets/image11.png)

!\[Проверка портов 80 и 81 внутри контейнера](assets/image12.png)

!\[Проверка опубликованного порта с хоста](assets/image13.png)

!\[Принудительное удаление контейнера](assets/image14.png)

\---

## Задача 4. Общая директория между контейнерами CentOS и Debian

### Выполнение

Запущены два контейнера в фоновом режиме. Текущий каталог хостовой системы подключён в каждом контейнере как `/data` с помощью `-v`:

```bash
docker run -d --name centos-t4 -v "$(pwd)":/data centos:7 sleep infinity
docker run -d --name debian-t4 -v "$(pwd)":/data debian:bookworm sleep infinity
```

`pwd` — команда, которая выводит путь к текущему рабочему каталогу. Подстановка `$(pwd)` передаёт этот путь Docker.

В первом контейнере создан файл:

```bash
docker exec -it centos-t4 bash
printf 'Файл создан в контейнере CentOS\\\\n' > /data/from-centos.txt
exit
```

На хостовой машине создан ещё один файл:

```bash
printf 'Файл создан на хостовой системе\\\\n' > ./from-host.txt
```

Во втором контейнере проверено содержимое общей директории:

```bash
docker exec -it debian-t4 sh -c \\\\
  'ls -la /data \\\&\\\& cat /data/from-centos.txt \\\&\\\& cat /data/from-host.txt'
```

**Результат:** оба контейнера используют один и тот же каталог хостовой системы. Поэтому файл, созданный в CentOS, виден в Debian, а файл, созданный на хосте, также доступен из контейнера Debian.

### Скриншот

!\[Общая директория CentOS и Debian](assets/image15.png)

\---

## Задача 5. Docker Compose, локальный Registry и Portainer

### Создание Compose-файлов

Создан каталог `/tmp/ZGU/docker/task` с двумя файлами.

Файл `compose.yaml`:

```yaml
include:
  - docker-compose.yaml

services:
  portainer:
    image: portainer/portainer-ce:latest
    network\\\_mode: host
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
```

Файл `docker-compose.yaml`:

```yaml
version: "3"
services:
  registry:
    image: registry:2
    ports:
      - "5000:5000"
```

### Какой файл выбирается Docker Compose

Когда в каталоге находятся несколько файлов с поддерживаемыми именами, Docker Compose использует файл с приоритетным стандартным именем `compose.yaml`. В первоначальном запуске был выбран `compose.yaml`, что подтверждалось предупреждением о нескольких файлах конфигурации.

Чтобы подключить второй манифест, в `compose.yaml` использована директива `include`, указывающая на `docker-compose.yaml`. Благодаря этому в проект включены оба сервиса: `portainer` и `registry`.

Проверка списка сервисов:

```bash
docker compose config --services
```

### Запуск сервисов

```bash
sudo docker compose up -d
```

Параметр `-d` означает detached mode: контейнеры запускаются в фоновом режиме, а терминал возвращается к командной строке.

### Публикация образа в локальном Registry

Образ `custom-nginx` опубликован в локальном Registry под тегом `latest`. Использовались команды:

```bash
docker tag edinorog616/custom-nginx:1.0.0 \\\\
  127.0.0.1:5000/custom-nginx:latest

docker push 127.0.0.1:5000/custom-nginx:latest
```

Наличие образа проверено через Registry HTTP API:

```bash
curl http://127.0.0.1:5000/v2/\\\_catalog
curl http://127.0.0.1:5000/v2/custom-nginx/tags/list
```

### Настройка Portainer и развёртывание Stack

Portainer доступен по адресу:

http://127.0.0.1:9000

После первоначальной настройки учётной записи администратора выбрано локальное Docker-окружение. В разделе **Stacks → Add stack → Web editor** развёрнут следующий Compose-манифест:

```yaml
version: "3"
services:
  nginx:
    image: 127.0.0.1:5000/custom-nginx:latest
    ports:
      - "9090:80"
```

Контейнер Nginx использует образ из локального Registry. Проверка страницы выполнялась по адресу:

http://127.0.0.1:9090

### Inspect контейнера в Portainer

В разделе Containers выбран контейнер Nginx, открыта функция **Inspect**. В режиме **Tree** раскрыт объект `Config`. Скриншоты показывают начало и продолжение требуемого диапазона полей, включая `AppArmorProfile` и `Driver`.

!\[Portainer: состояние контейнера](assets/image1.png)

!\[Portainer Inspect: начало объекта](assets/image2.png)

!\[Portainer Inspect: поля Config и Env](assets/task5-inspect-middle.png)

!\[Portainer Inspect: поле Driver](assets/task5-inspect-driver.png)

### Удаление одного Compose-манифеста и повторный запуск

Для проверки поведения Compose удалён файл `compose.yaml`:

```bash
rm compose.yaml
sudo docker compose up -d
```

После удаления `compose.yaml` Docker Compose использовал оставшийся `docker-compose.yaml`. В выводе появилось предупреждение, что атрибут `version` устарел, игнорируется и его следует удалить. Также первый запуск без `sudo` завершился отказом в доступе к Docker Socket; запуск с `sudo` выполнился успешно.

**Смысл предупреждения:** в современных версиях Docker Compose поле `version` больше не требуется для определения версии спецификации. Оно игнорируется, поэтому его следует удалить из `docker-compose.yaml`, оставив `services` и описание сервиса `registry`.

> На приложенном скриншоте подтверждены удаление `compose.yaml`, предупреждение и успешный запуск Registry с `sudo`. Удаление строки `version` после этого скриншотом не подтверждено; если преподаватель требует показать выполнение предложенного действия, удалите её и повторно выполните `sudo docker compose up -d`, добавив новый скриншот.

### Остановка Compose-проекта

Для остановки проекта одной командой использована:

```bash
sudo docker compose down --remove-orphans
```

Команда останавливает и удаляет контейнеры проекта, а также удаляет оставшиеся контейнеры-сироты, связанные с проектом.

### Скриншоты

!\[Проверка Registry и вывод страницы Nginx](assets/image3.png)

!\[Проверка сервисов Compose](assets/image16.png)

!\[Docker Hub: опубликованный образ](assets/image17.png)

!\[Compose: удаление compose.yaml и повторный запуск](assets/task5-remove-compose-up.png)

!\[Compose: предупреждение и остановка проекта](assets/task5-compose-warning-down.png)

!\[Содержимое compose.yaml с include](assets/task5-compose-yaml.png)

\---

## Итоги

В ходе практической работы были изучены основные операции Docker и Docker Compose: создание собственного образа, публикация в Docker Hub, запуск и управление контейнерами, проброс портов, подключение общей директории, работа с локальным Registry и развёртывание приложения через Portainer.

В результате создан и опубликован образ `edinorog616/custom-nginx:1.0.0`, проверена работа Nginx, изучено влияние изменения внутреннего порта контейнера на публикацию портов Docker, а также развёрнуты сервисы Registry и Portainer.

**Примечание:** дополнительное необязательное задание по исправлению опубликованного порта после изменения конфигурации Nginx не выполнялось.

