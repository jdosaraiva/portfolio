# devsaraiva.cloud — portfólio

Site estático (HTML + CSS + JS puro, sem build).

```
portfolio/
├── index.html
└── assets/
    ├── styles.css
    ├── main.js
    └── favicon.svg
```

## Rodar local

```powershell
python -m http.server 5173 --directory portfolio
```

Abrir http://localhost:5173

## Publicar (VPS Hostinger + Nginx)

- VPS: `srv2207186.hstgr.cloud` (189.24.23.70), Ubuntu 26.04
- SSH: `ssh devsaraiva` (alias em `~/.ssh/config`, chave `~/.ssh/devsaraiva_vps`)
- Raiz web: `/var/www/devsaraiva.cloud`
- Nginx: `/etc/nginx/sites-available/devsaraiva.cloud`
- HTTPS: Let's Encrypt via certbot, renovação automática (`certbot.timer`)

Deploy (rodar de dentro de `portfolio/`, no Git Bash):

```bash
tar czf - index.html assets | ssh devsaraiva 'tar xzf - -C /var/www/devsaraiva.cloud && chown -R www-data:www-data /var/www/devsaraiva.cloud'
```

Obs.: o `curl` do Git Bash no Windows (Schannel) falha no HTTPS deste site;
use navegador ou `Invoke-WebRequest` para testar.
