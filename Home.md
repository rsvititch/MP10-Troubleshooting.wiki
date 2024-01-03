# 1. Docker
Статус контейнеров:

`sudo docker ps -a --format "{{.Status}}\t{{.Names}}"`

Статус всех контейнеров, относящихся к core:

`sudo docker ps -a --format "{{.Status}}\t{{.Names}}" -f name=\\.core`

