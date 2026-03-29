## vk-turn-proxy-docker

Russian: [README_ru.md](README_ru.md).

Just a dockerized version of [vk-turn-proxy](https://github.com/cacggghp/vk-turn-proxy) + [WG Easy](https://github.com/wg-easy/wg-easy) setup.

### vk-turn-proxy (server)

To run, create `.env_server` at `vtp` dir and when:

```bash
docker compose -f docker-compose-server up -d --build --force-recreate
```

### vk-turn-proxy (client)

To run, create `.env_client` at `vtp` dir and when:

```bash
docker compose -f docker-compose-client up -d --build --force-recreate
```

### WG Easy (server)

To run, create `.env` at `wg_easy` dir and when:

```bash
docker compose up -d
```

When go to http://localhost:7777 (ADMIN_HOST:ADMIN_PORT), obtain a WG config, and change `Endpoint` to `127.0.0.1:9000` (LISTEN_ADDR) in it.
