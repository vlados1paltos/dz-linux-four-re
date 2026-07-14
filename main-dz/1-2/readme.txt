Приобрел домен, настроил его на сервер.
Убедился в том, что домен указывает на IP-адрес сервера.

Установил на сервер Nginx посредством следующих команд:
ssh root@157.22.191.121 (зашел на сервер)
sudo apt update (обновил список доступных пакетов)
sudo apt update -y (обновил установленный пакеты)
sudo apt install nginx -y (установил Nginx на сервер)
sudo systemctl start nginx (запустил Nginx)
sudo systemctl enable nginx (добавил его в автозагрузку)
sudo systemctl status nginx (проверил статут Nginx)

Установил Cerbot и плагин для Nginx на сервер:
sudo pacman -Syu
sudo pacman -S certbot certbot-nginx

