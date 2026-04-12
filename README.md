# AIS Mod — Download Site

A clean, responsive, single-page website for downloading **AIS** — the **Automatic Inventory Sorting** Minecraft mod.

## 🚀 Deploy on a VPS (Docker — recommended)

```bash
# 1. Clone the repo
git clone https://github.com/Bear615/site.git
cd site

# 2. Start the server (runs on port 80)
docker compose up -d
```

That's it. The site is now live on `http://YOUR_VPS_IP`.

### Using a custom domain + HTTPS

1. Point your domain's A record to your VPS IP.
2. Install [Certbot](https://certbot.eff.org/) and obtain a certificate:
   ```bash
   sudo apt install certbot
   sudo certbot certonly --standalone -d ais.yourdomain.com
   ```
3. Uncomment the Let's Encrypt volume in `docker-compose.yml` and add an
   `ssl_certificate` block to `nginx.conf`.
4. Restart: `docker compose restart`

---

## 🛠 Deploy without Docker (plain nginx)

```bash
# Install nginx
sudo apt update && sudo apt install -y nginx

# Copy files
sudo cp -r . /var/www/ais
sudo cp nginx.conf /etc/nginx/sites-available/ais
sudo ln -s /etc/nginx/sites-available/ais /etc/nginx/sites-enabled/ais
sudo nginx -t && sudo systemctl reload nginx
```

---

## 📁 File structure

```
site/
├── index.html        # The entire website (no build step needed)
├── nginx.conf        # Production nginx config
├── docker-compose.yml
└── README.md
```

## ✏️ Customising

| What | Where |
|---|---|
| Mod name / description | `index.html` — hero section |
| Download link | `index.html` — the `<a href="...">` in the Download section |
| Stats numbers | `index.html` — `data-count` attributes on `.stat-num` elements |
| Accent colours | `index.html` — the `--accent` and `--accent-2` CSS variables |
