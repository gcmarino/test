# oh-taku-redirects

Nginx container that serves under oh-taku.com:

- `/farmacorp/` -> https://farmacorp.com/ (reverse proxy)
- `/amarket/` -> https://amarket.com.bo/ (reverse proxy)

## Deploy on Dokploy

1. Create an Application, source = this repo, Build Type = Dockerfile.
2. Domains: add `test.oh-taku.com` (later `oh-taku.com`), container port `80`, HTTPS on.
3. Deploy.

Known issue: Shopify returns 429 for collection and product pages requested through the proxy.

## Local test

```sh
docker build -t oh-taku-redirects .
docker run --rm -p 8080:80 oh-taku-redirects
curl -I http://localhost:8080/farmacorp
```
