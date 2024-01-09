# 1. Docker
Статус контейнеров:

`sudo docker ps -a --format "{{.Status}}\t{{.Names}}"`

Статус всех контейнеров, относящихся к core:

`sudo docker ps -a --format "{{.Status}}\t{{.Names}}" -f name=\\.core`

Статус всех контейнеров, относящихся к kb:

`sudo docker ps -a --format "{{.Status}}\t{{.Names}}" -f name=\\.kb`

Статус всех контейнеров, относящихся к mc:

`sudo docker ps -a --format "{{.Status}}\t{{.Names}}" -f name=\\.managementandconfiguration`

Сведения о загруженности контейнеров:

`sudo docker stats --no-stream $(sudo docker ps -q )`

SIEM сервер: часть сервисов сделано как контейнеры, часть как стандартные демоны linux
Список и статус сервисов SIEM:

`systemctl list-units --type=service --all siemserver\*`

Список контейнеров SIEM server:

`sudo docker ps -a --format "{{.Status}}\t{{.Names}}" -f name=\\.siemserver`

Статус Elastic:

`systemctl status elastic*.service`

`curl 127.0.0.1:9200/_cluster/health?pretty`
