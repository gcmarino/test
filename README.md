# oh-taku-redirects

Nginx container that redirects:

- `/farmacorp` -> https://farmacorp.com.bo/
- `/amarket` -> https://amarket.com.bo/

## Deploy on Dokploy

1. Create an Application, source = this repo, Build Type = Dockerfile.
2. Domains: add `test.oh-taku.com` (later `oh-taku.com`), container port `80`, HTTPS on.
3. Deploy.

Redirects use 302 for testing. Switch to 301 in `default.conf` when final.

## Local test

```sh
docker build -t oh-taku-redirects .
docker run --rm -p 8080:80 oh-taku-redirects
curl -I http://localhost:8080/farmacorp
```
