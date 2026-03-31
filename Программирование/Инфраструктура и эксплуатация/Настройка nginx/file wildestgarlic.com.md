---
type: note
created_at: 2026-03-28
theme: Программирование
topics:
  - Программирование
  - Инфраструктура
  - Nginx
status: active
---

# File wildestgarlic.com

## Коротко

Пример файла `/etc/nginx/sites-enabled/wildestgarlic.com`.

```nginx
server {
    server_name wildestgarlic.com;

    location / {
        proxy_pass http://localhost:3000/;

        proxy_set_header   X-Forwarded-For $remote_addr;
        proxy_set_header   Host $http_host;
        proxy_set_header   Upgrade $http_upgrade;
        proxy_set_header   Connection "Upgrade";
        proxy_set_header   Host $host;
    }
}
```
