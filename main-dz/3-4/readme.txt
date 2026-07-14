Использовал certbot для автоматической настройки https:
sudo certbot --nginx -d sy-training.site -d www.sy-training.site

Заменил yourdomain.com на преобретенный мной.
В терминале указал свой email для уведомлений.
Согласился с условиями использования let's encrypt.
Выбрал перенаправлять http-трафик на https.

После успешной настройки certbot проверил доступность сайта по адресу:
https://sy-training.site и https://www.sy-training.site
