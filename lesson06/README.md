# Nginx web server

A simple website running on Nginx in Ubuntu (WSL), served on port 8080.

## Files

- `nginx.conf`: copy of `/etc/nginx/sites-available/default`
- `index.html`: the home page, served from `/var/www/html`

## Set up

```bash
sudo apt update
sudo apt install -y nginx
sudo cp nginx.conf /etc/nginx/sites-available/default
sudo cp index.html /var/www/html/index.html
sudo nginx -t
sudo systemctl reload nginx
```

Run these commands from this folder. They replace the default Nginx site.

## Check that it works

```bash
systemctl status nginx
sudo ss -tlnp | grep nginx
curl -I http://localhost:8080
```

Expected: `active (running)`, port `8080`, and `200 OK`.

## Logs

```bash
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
```

## Problem I fixed (practice exercise)

- **Symptom:** the site was down and Nginx would not restart.
- **Investigation:** `sudo nginx -t` reported `invalid parameter "listen"` at line 41.
- **Cause:** the `;` was missing at the end of both `listen` lines. Nginx kept reading and only reported the error further down, at line 41.
- **Fix:** added the missing `;`, ran `sudo nginx -t` again, then restarted Nginx.
- **Lesson:** the real mistake can be above the line in the error message. Always run `nginx -t` before reloading.
