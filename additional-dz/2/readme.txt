Добавил SSL-директивы напрямую в конфигурационный файл сайта:
/etc/nginx/sites-available/default

Добавленные директивы:
ssl_protocols TLSv1.2 TLSv1.3;
ssl_prefer_server_ciphers on;
ssl_ciphers "EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH";
ssl_session_cache shared:SSL:10m;
ssl_session_timeout 10m;

После изменения проверил конфигурацию Nginx командой:
nginx -t

Проверка прошла успешно:
syntax is ok
test is successful
