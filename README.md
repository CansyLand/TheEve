# TheEve

Website for [theeve.eu](https://theeve.eu).

## Hosting

- Server: `privatai-beta` (49.13.0.233), Linux user `theeve`.
- The repo is cloned to `/home/theeve/theeve`. nginx serves `public/` as static files (no app process).
- nginx vhost: `/etc/nginx/sites-available/theeve.eu`; TLS from Let's Encrypt (certbot).

## Deploy

Push to `main`, then on the server:

```bash
ssh cansy 'sudo -u theeve git -C /home/theeve/theeve pull --ff-only'
```
