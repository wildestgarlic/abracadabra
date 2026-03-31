---
type: note
created_at: 2026-03-28
theme: Программирование
topics:
  - Программирование
  - Инфраструктура
  - Minecraft
status: active
---

# File docker-compose.yml

## Коротко

Пример `docker-compose.yml` для сервера Minecraft.

```yaml
name: minecraft

services:
  server:
    image: marctv/minecraft-papermc-server:1.21.10
    restart: always
    container_name: minecraft-server
    environment:
      MEMORYSIZE: "4G"
      PAPERMC_FLAGS: ""
    volumes:
      - minecraftserver:/data
    ports:
      - "25565:25565"
    # The following allow `docker attach minecraft` to work
    stdin_open: true
    tty: true

volumes:
  minecraftserver:
```
