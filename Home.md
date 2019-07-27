Задача:

Запустить машинку на Google Cloud и там HTTP сервер. Но так, чтобы снаружи можно было на сервер ходить по
HTTPS (достаточно self-signed сертификата).

Решение:

- сервер запускаем на localhost:8080 без SSL
- создаем self-signed SSL сертификат
- поднимаем и конфигурируем `nginx`, задачей которого будет принимать (terminate) HTTPS трафик, и передавать запросы на http://localhost:8080

## Машинка на CGloud

Из Google Cloud Console, находим "Compute Envine/VM Instances" и жмем "Create New Instance".

Вместо standard выбираем машинку подешевле - micro пойдет.

Вместо Debian 9 выбираем Ubuntu 18.04LTS

Включаем Allow HTTP, Allow HTTPS

Жмем "Create" и ждём пока раскрутится

### Статический IP адрес нужен!
В консоли идем в "VPC networking/External IP addresses". Находим нашу машинку и меняем тип внешнего
адреса с Ephemeral на Static.

Получили внешний статический адрес 35.35.35.36 (например)

### Подготовка

Входим на машину прямо из консоли (SSH).

И обновляем всё ПО
```
sudo apt-get update
sudo apt-get upgrade -y
```

Теперь ставим `nginx`:
```
sudo apt-get install nginx
```

## Создаем self-signed сертификат

IMPORTANT: Надо знать внешний IP-адрес и указать его как FQDN при создании сертификата (будет такой вопрос
в интерактивной сессии при создании сертификата)

Удобно создавать сертификат прямо в `/etc/nginx`:
```
cd /etc/nginx
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/nginx/cert.key -out /etc/nginx/cert.crt
```

### Настраиваем конфигурацию `nginx`

Опять же, надо знать внешний IP-адрес нашей машинки.

Берем вот эту конфигурацию и записываем в `/etc/nginx/sites-enabled/default`
```
sudo vi /etc/nginx/sites-enabled/default 
```

```
server {
    listen 80;
    return 301 https://$host$request_uri;
}

server {

    listen 443;
    server_name <<IP>>;

    ssl_certificate           /etc/nginx/cert.crt;
    ssl_certificate_key       /etc/nginx/cert.key;

    ssl on;
    ssl_session_cache  builtin:1000  shared:SSL:10m;
    ssl_protocols  TLSv1 TLSv1.1 TLSv1.2;
    ssl_ciphers HIGH:!aNULL:!eNULL:!EXPORT:!CAMELLIA:!DES:!MD5:!PSK:!RC4;
    ssl_prefer_server_ciphers on;

    access_log            /var/log/nginx/<<IP>>.access.log;

    location / {

      proxy_set_header        Host $host;
      proxy_set_header        X-Real-IP $remote_addr;
      proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header        X-Forwarded-Proto $scheme;

      # Fix the “It appears that your reverse proxy set up is broken" error.
      proxy_pass          http://localhost:8080;
      proxy_read_timeout  90;

      proxy_redirect      http://localhost:8080 https://<<IP>>;
    }
  }
```

В трёх местах надо заменить `<<IP>>` на реальный адрес.

Детали этой конфигурации смотри в https://www.digitalocean.com/community/tutorials/how-to-configure-nginx-with-ssl-as-a-reverse-proxy-for-jenkins

Теперь перестартуем `nginx` (не уверен что это требуется - может он сам заметит что файл поменялся?)

```
sudo systemctl restart nginx
```

### Проверим что nginx работает

```
curl -k https://<<IP>>
```

Ожидается что-то вроде:
```
curl https://35.35.35.36 -k
<html>
<head><title>502 Bad Gateway</title></head>
<body bgcolor="white">
<center><h1>502 Bad Gateway</h1></center>
<hr><center>nginx/1.14.0 (Ubuntu)</center>
</body>
</html>
```

502 - это успех! `nginx` смог принять HTTPS и пытался перенаправить дальше на http://localhost:8080. Тока
там пока ничего нет, вот и 502.

### Запустим сервер и проверим

```
python3 -m http.server 8080 &
```

И теперь:
```
curl https://35.35.35.36 -k
127.0.0.1 - - [27/Jul/2019 16:55:22] "GET / HTTP/1.0" 200 -
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8">
<title>Directory listing for /</title>
</head>
<body>
<h1>Directory listing for /</h1>
<hr>
<ul>
<li><a href="success.txt">success.txt</a></li>
</ul>
<hr>
</body>
</html>
```

Получили 200!

### Что дальше?

1. Попробуем снаружи тот же `curl -k`.

2. Остановим HTTP сервис
```
fg
^Ctrl+C
```

3. Напишем настоящий сервис и запустим на порту 8080

## Почистить всё
В облаке гугла мы используем два ресурса (возможно платных!): машинку и статический адрес.

Стираем машинку в Cloud Compute/VM Instances

Стираем статический адрес в VPC networking/External IP addresses

## PS
Большая часть информации взята из: https://www.digitalocean.com/community/tutorials/how-to-configure-nginx-with-ssl-as-a-reverse-proxy-for-jenkins
