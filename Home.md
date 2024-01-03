# 1. Docker
Статус контейнеров:

`sudo docker ps -a --format "{{.Status}}\t{{.Names}}"`

Статус всех контейнеров, относящихся к core:

`sudo docker ps -a --format "{{.Status}}\t{{.Names}}" -f name=\\.core`

Статус всех контейнеров, относящихся к kb:

`sudo docker ps -a --format "{{.Status}}\t{{.Names}}" -f name=\\.kb`

Сведения о загруженности контейнеров:

`sudo docker stats --no-stream $(sudo docker ps -q )`

Список и статус сервисов SIEM:

`systemctl list-units --type=service --all siemserver\*`


