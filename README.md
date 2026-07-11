# Домашнее задание к занятию 4 «Оркестрация группой Docker контейнеров на примере Docker Compose» - Стрельников Александр

## Задача 1

Сценарий выполнения задачи:
- Установите docker и docker compose plugin на свою linux рабочую станцию или ВМ.
- Если dockerhub недоступен создайте файл /etc/docker/daemon.json с содержимым: ```{"registry-mirrors": ["https://mirror.gcr.io", "https://daocloud.io", "https://c.163.com/", "https://registry.docker-cn.com"]}```
- Зарегистрируйтесь и создайте публичный репозиторий  с именем "custom-nginx" на https://hub.docker.com (ТОЛЬКО ЕСЛИ У ВАС ЕСТЬ ДОСТУП);
- скачайте образ nginx:1.29.0;
- Создайте Dockerfile и реализуйте в нем замену дефолтной индекс-страницы(/usr/share/nginx/html/index.html), на файл index.html с содержимым:
```
<html>
<head>
Hey, Netology
</head>
<body>
<h1>I will be DevOps Engineer!</h1>
</body>
</html>
```
- Соберите и отправьте созданный образ в свой dockerhub-репозитории c tag 1.0.0 (ТОЛЬКО ЕСЛИ ЕСТЬ ДОСТУП). 
- Предоставьте ответ в виде ссылки на https://hub.docker.com/<username_repo>/custom-nginx/general .

### Решение:

Ссылка на Docker репозиторий: https://hub.docker.com/repository/docker/stvrrow/custom-nginx/general

---

## Задача 2
1. Запустите ваш образ custom-nginx:1.0.0 командой docker run в соответвии с требованиями:
- имя контейнера "ФИО-custom-nginx-t2"
- контейнер работает в фоне
- контейнер опубликован на порту хост системы 127.0.0.1:8080
2. Не удаляя, переименуйте контейнер в "custom-nginx-t2"
3. Выполните команду ```date +"%d-%m-%Y %T.%N %Z" ; sleep 0.150 ; docker ps ; ss -tlpn | grep 127.0.0.1:8080  ; docker logs custom-nginx-t2 -n1 ; docker exec -it custom-nginx-t2 base64 /usr/share/nginx/html/index.html```
4. Убедитесь с помощью curl или веб браузера, что индекс-страница доступна.

В качестве ответа приложите скриншоты консоли, где видно все введенные команды и их вывод.

### Решение:

*Скриншот с выполнением команд:*

![screen_1](https://github.com/Stvrrow/05-virt-03-docker-intro/blob/main/img/img1.png)

---

## Задача 3
1. Воспользуйтесь docker help или google, чтобы узнать как подключиться к стандартному потоку ввода/вывода/ошибок контейнера "custom-nginx-t2".
2. Подключитесь к контейнеру и нажмите комбинацию Ctrl-C.
3. Выполните ```docker ps -a``` и объясните своими словами почему контейнер остановился.
4. Перезапустите контейнер
5. Зайдите в интерактивный терминал контейнера "custom-nginx-t2" с оболочкой bash.
6. Установите любимый текстовый редактор(vim, nano итд) с помощью apt-get.
7. Отредактируйте файл "/etc/nginx/conf.d/default.conf", заменив порт "listen 80" на "listen 81".
8. Запомните(!) и выполните команду ```nginx -s reload```, а затем внутри контейнера ```curl http://127.0.0.1:80 ; curl http://127.0.0.1:81```.
9. Выйдите из контейнера, набрав в консоли  ```exit``` или Ctrl-D.
10. Проверьте вывод команд: ```ss -tlpn | grep 127.0.0.1:8080``` , ```docker port custom-nginx-t2```, ```curl http://127.0.0.1:8080```. Кратко объясните суть возникшей проблемы.
11. * Это дополнительное, необязательное задание. Попробуйте самостоятельно исправить конфигурацию контейнера, используя доступные источники в интернете. Не изменяйте конфигурацию nginx и не удаляйте контейнер. Останавливать контейнер можно. [пример источника](https://www.baeldung.com/linux/assign-port-docker-container)
12. Удалите запущенный контейнер "custom-nginx-t2", не останавливая его.(воспользуйтесь --help или google)

В качестве ответа приложите скриншоты консоли, где видно все введенные команды и их вывод.

### Решение:

*Подключение к стандартному потоку ввода:*

![STDIN](https://github.com/Stvrrow/05-virt-03-docker-intro/blob/main/img/img2.png)

*Результат ```docker ps -a``` и перезапуск контейнера*

![docker_ps](https://github.com/Stvrrow/05-virt-03-docker-intro/blob/main/img/img3.png)

Контейнер работает пока запущен процесс nginx в режиме daemon off. Когда я нажал Ctrl+C в режиме docker attach, сигнал был передан процессу nginx. Nginx получил сигнал SIGINT и завершил работу. Так как главный процесс завершился, контейнер автоматически остановился.

*Вход в интерактивный терминал контейнера и установка редактора nano:*

![interactive_terminal](https://github.com/Stvrrow/05-virt-03-docker-intro/blob/main/img/img4.png)

*Редактирование файла "/etc/nginx/conf.d/default.conf", перезапуск и проверка nginx*

![edit_nginx](https://github.com/Stvrrow/05-virt-03-docker-intro/blob/main/img/img5.png)

*Проверка вывода команд: ```ss -tlpn | grep 127.0.0.1:8080``` , ```docker port custom-nginx-t2```, ```curl http://127.0.0.1:8080```*

![nginx_local_test](https://github.com/Stvrrow/05-virt-03-docker-intro/blob/main/img/img6.png)

После изменения порта в конфигурации Nginx с 80 на 81, проброс портов (-p 127.0.0.1:8080:80) продолжает направлять трафик с хоста на порт 80 контейнера, где Nginx больше не слушает. В результате запросы на 127.0.0.1:8080 не могут быть обработаны, так как внутри контейнера активен только порт 81.

---

## Задача 4


- Запустите первый контейнер из образа ***centos*** c любым тегом в фоновом режиме, подключив папку  текущий рабочий каталог ```$(pwd)``` на хостовой машине в ```/data``` контейнера, используя ключ -v.
- Запустите второй контейнер из образа ***debian*** в фоновом режиме, подключив текущий рабочий каталог ```$(pwd)``` в ```/data``` контейнера. 
- Подключитесь к первому контейнеру с помощью ```docker exec``` и создайте текстовый файл любого содержания в ```/data```.
- Добавьте ещё один файл в текущий каталог ```$(pwd)``` на хостовой машине.
- Подключитесь во второй контейнер и отобразите листинг и содержание файлов в ```/data``` контейнера.


В качестве ответа приложите скриншоты консоли, где видно все введенные команды и их вывод.

### Решение:

*Скриншот с выполнением команд:*

![screen_2](https://github.com/Stvrrow/05-virt-03-docker-intro/blob/main/img/img7.png)


## Задача 5

1. Создайте отдельную директорию(например /tmp/netology/docker/task5) и 2 файла внутри него.
"compose.yaml" с содержимым:
```
version: "3"
services:
  portainer:
    network_mode: host
    image: portainer/portainer-ce:latest
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
```
"docker-compose.yaml" с содержимым:
```
version: "3"
services:
  registry:
    image: registry:2

    ports:
    - "5000:5000"
```

И выполните команду "docker compose up -d". Какой из файлов был запущен и почему? (подсказка: https://docs.docker.com/compose/compose-application-model/#the-compose-file )

2. Отредактируйте файл compose.yaml так, чтобы были запущенны оба файла. (подсказка: https://docs.docker.com/compose/compose-file/14-include/)

3. Выполните в консоли вашей хостовой ОС необходимые команды чтобы залить образ custom-nginx как custom-nginx:latest в запущенное вами, локальное registry. Дополнительная документация: https://distribution.github.io/distribution/about/deploying/
4. Откройте страницу "https://127.0.0.1:9000" и произведите начальную настройку portainer.(логин и пароль адмнистратора)
5. Откройте страницу "http://127.0.0.1:9000/#!/home", выберите ваше local  окружение. Перейдите на вкладку "stacks" и в "web editor" задеплойте следующий компоуз:

```
version: '3'

services:
  nginx:
    image: 127.0.0.1:5000/custom-nginx
    ports:
      - "9090:80"
```
6. Перейдите на страницу "http://127.0.0.1:9000/#!/2/docker/containers", выберите контейнер с nginx и нажмите на кнопку "inspect". В представлении <> Tree разверните поле "Config" и сделайте скриншот от поля "AppArmorProfile" до "Driver".

7. Удалите любой из манифестов компоуза(например compose.yaml).  Выполните команду "docker compose up -d". Прочитайте warning, объясните суть предупреждения и выполните предложенное действие. Погасите compose-проект ОДНОЙ(обязательно!!) командой.

В качестве ответа приложите скриншоты консоли, где видно все введенные команды и их вывод, файл compose.yaml , скриншот portainer c задеплоенным компоузом.

### Решение:

*Создание директории и файлов. Выполнение "docker compose up -d":*

![compose](https://github.com/Stvrrow/05-virt-03-docker-intro/blob/main/img/img8.png)

Был запущен файл compose.yaml, потому что Docker Compose по умолчанию ищет файлы в следующем порядке приоритета:

compose.yaml
compose.yml
docker-compose.yaml
docker-compose.yml

*Редактирование файла compose.yaml:*

![edit_compose](https://github.com/Stvrrow/05-virt-03-docker-intro/blob/main/img/img9.png)

*Заливка образа custom-nginx в локальный registry:*

![custom_nginx](https://github.com/Stvrrow/05-virt-03-docker-intro/blob/main/img/img10.png)

*Настройка portainer:*

![portainer_1](https://github.com/Stvrrow/05-virt-03-docker-intro/blob/main/img/img11.png)

![portainer_2](https://github.com/Stvrrow/05-virt-03-docker-intro/blob/main/img/img12.png)

*Результат деплоя компоуза:*

![deploy_compose](https://github.com/Stvrrow/05-virt-03-docker-intro/blob/main/img/img13.png)

*Скриншот Tree контейнера:*

![tree](https://github.com/Stvrrow/05-virt-03-docker-intro/blob/main/img/img14.png)

*Удаление манифеста и выключение проекта:*

![down](https://github.com/Stvrrow/05-virt-03-docker-intro/blob/main/img/img15.png)

Файл docker-compose.yaml использует устаревшую версию формата (version: "3"). Указание атрибута version больше не требуется.

---