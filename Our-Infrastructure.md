## Our Infrastructure
- **DB Server:** Managed Postgres DB on Railway
- **Model Scanning Server:** 1GB RAM, 1vCPU docker server on Vultr
- **Storage:** Cloudflare R2
- **CDN:** Cloudflare
- **Image Processing:** Cloudflare Images + [Worker proxy](https://github.com/civitai/cf-images-r2-cache)
- **Next JS Server:** Railway (8 vCPU, 8GB Ram)