Открыл конфигурационный файл сайта:
sudo nano /etc/nginx/sites-available/default

Редирект HTTP → HTTPS был автоматически добавлен Certbot после команды:
sudo certbot --nginx -d sy-training.site -d www.sy-training.site

В конфиге появились правила:
return 301 https://$host$request_uri;

Поэтому отдельный server-блок вручную не добавлял, чтобы не дублировать редирект и не сломать конфигурацию Nginx.

Перезапустил Nginx:
sudo systemctl restart nginx
