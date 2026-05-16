# Amnezia API Setup

Настройка Amnezia API для автоматической выдачи VPN-ключей.

## Автор

Используется API от **kyoresuas**: https://github.com/kyoresuas/amnezia-api

## Быстрая установка

git clone https://github.com/kyoresuas/amnezia-api.git
cd amnezia-api
bash ./scripts/setup.sh

## Настройка контейнера

docker run -d \
  --name amnezia-awg \
  --cap-add NET_ADMIN \
  --device /dev/net/tun \
  -p 51820:51820/udp \
  -p 51821:51821/tcp \
  -e WG_HOST=31.76.127.74 \
  -e PASSWORD=admin123 \
  --restart unless-stopped \
  ghcr.io/wg-easy/wg-easy:13

## Устранение ошибки PresharedKey

docker exec amnezia-awg sh -c "cat > /usr/local/bin/wg << 'INNER'
#!/bin/sh
if [ \"\$1\" = \"syncconf\" ]; then
    shift
    grep -v '^PresharedKey=$' \"\$1\" | /usr/bin/wg.original syncconf wg0 /dev/stdin 2>/dev/null || true
else
    /usr/bin/wg.original \"\$@\"
fi
INNER"

docker exec amnezia-awg chmod +x /usr/local/bin/wg
docker exec amnezia-awg cp /usr/bin/wg /usr/bin/wg.original 2>/dev/null || true
docker exec amnezia-awg ln -sf /usr/local/bin/wg /usr/bin/wg

## Проверка работы

curl http://localhost:4001/healthz

## Создание клиента

API_KEY="97f24d00ce90eaed9bf7b34688cebe1d228797fbe7503547ba3afd6b76fd6ebe"
curl -X POST http://localhost:4001/clients \
  -H "Content-Type: application/json" \
  -H "x-api-key: $API_KEY" \
  -d '{"clientName": "test_client", "protocol": "amneziawg"}'
