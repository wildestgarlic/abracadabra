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

# Basic Auth With .htpassword Files

## Коротко

Пример для авторизации `bluemap`.

```bash
sudo apt install apache2-utils

sudo htpasswd -c /etc/nginx/bluemap.wildestgarlic.com.htpasswd bluemap
```
