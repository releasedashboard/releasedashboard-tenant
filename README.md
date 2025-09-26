# releasedashboard-tenant

This repo will allow you to deploy a tenant instance of Release Dashboard on a Linux server or VPS

## Contains

- Caddy web server / reverse proxy with HTTPS
- Astro.js front end
- Node.js with hono for APIs
- MariaDB SQL database
- NATS/io + Jetstream for event streaming and pub/sub 

## Uses

- AuthKit / WorkOS
- S3 compatible object storage (Cloudflare R2, Digital Ocean Spaces, Linode Object Storage)
- CDN (Cloudflare)
- Let's Encrypt TLS with DNS-01 for nested subdomains

