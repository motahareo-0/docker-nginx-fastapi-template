# docker-nginx-fastapi-template

A minimal production-style setup for a FastAPI app on a single Ubuntu server:
Nginx reverse proxy with SSL, PostgreSQL, Redis, and Docker Compose.
Only Nginx is exposed to the internet; the database and Redis live on a private Docker network.

## Architecture

```
Internet ──► UFW (22, 80, 443) ──► Nginx ──► FastAPI app ──► PostgreSQL
                                                         └──► Redis
```

- `web` network: Nginx and the app
- `backend` network: app, PostgreSQL, Redis (no published ports)

## 1. Server preparation (Ubuntu 24.04)

### Create a deploy user and use SSH keys

On the server, as root:

```bash
adduser deploy
usermod -aG sudo deploy
```

On your own machine:

```bash
ssh-copy-id deploy@SERVER_IP
ssh deploy@SERVER_IP        # confirm key login works
```

### Harden SSH

Edit `/etc/ssh/sshd_config` and set:

```
PermitRootLogin no
PasswordAuthentication no
```

Check that no file in `/etc/ssh/sshd_config.d/` overrides these values, then verify the effective settings:

```bash
sudo sshd -t
sudo sshd -T | grep -E 'passwordauthentication|permitrootlogin'
sudo systemctl restart ssh
```

> Keep your current SSH session open and test a new login from a second terminal before closing it.

### Firewall (UFW)

Allow SSH **before** enabling the firewall:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status verbose
```

### Install Docker

Follow the official instructions for Ubuntu: https://docs.docker.com/engine/install/ubuntu/

```bash
sudo usermod -aG docker deploy   # then log out and back in
docker compose version
```

> Members of the `docker` group effectively have root access on the host. Only add trusted users.

## 2. Deploy

```bash
git clone https://github.com/<you>/docker-nginx-fastapi-template.git app
cd app
cp .env.example .env     # then edit with real values
docker compose config    # validate the file
```

Set `APP_IMAGE` in `.env` to your application image. The app must expose `/health` on port 8000
(used by the healthcheck) and have `python` available in the image.

## 3. SSL certificate with Certbot (webroot)

1. Temporarily comment out the `listen 443` server block in `nginx/conf.d/app.conf`
   (Nginx will not start with a missing certificate), set your domain, and start the stack:

   ```bash
   docker compose up -d
   ```

2. Request the certificate:

   ```bash
   docker run --rm \
     -v "$(pwd)/certbot/conf:/etc/letsencrypt" \
     -v "$(pwd)/certbot/www:/var/www/certbot" \
     certbot/certbot certonly --webroot -w /var/www/certbot \
     -d example.com --email you@example.com --agree-tos --no-eff-email
   ```

3. Re-enable the 443 block and reload Nginx:

   ```bash
   docker compose exec nginx nginx -s reload
   ```

### Automatic renewal

Add to the deploy user's crontab (`crontab -e`):

```
0 3 * * * cd /home/deploy/app && docker run --rm -v "$(pwd)/certbot/conf:/etc/letsencrypt" -v "$(pwd)/certbot/www:/var/www/certbot" certbot/certbot renew --quiet && docker compose exec -T nginx nginx -s reload
```

> If a CDN sits in front of your domain, make sure it forwards `/.well-known/acme-challenge/` to your server,
> or use the DNS-01 challenge instead.

## 4. Docker and UFW: an important caveat

Ports published by Docker (`ports:` in Compose) are added to iptables directly and **bypass UFW rules**.
This template publishes only 80 and 443. Never publish `5432` or `6379`.

Verify what is actually listening and reachable:

```bash
docker compose ps
sudo ss -tlnp
sudo ufw status verbose
# from another machine:
nmap -Pn SERVER_IP
```

## 5. Useful checks

```bash
docker compose logs -f nginx
docker compose logs -f app
curl -I https://example.com
docker compose exec db pg_isready
```

## 6. CI/CD

A sample GitLab CI pipeline (build, push to registry, deploy over SSH on a version tag)
is in [`examples/gitlab-ci.example.yml`](examples/gitlab-ci.example.yml).

## Notes

- Never commit `.env` or certificate files.
- Replace all `change-me` values and `example.com` before use.