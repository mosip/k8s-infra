# SSL Certificates with Letsencrypt

* Install `python3`.
* Install letsencrypt and certbot packages.
```
sudo apt install letsencrypt
sudo apt install certbot python3-certbot-nginx
```
* Generate certificates for your domain name.
```
sudo certbot certonly --agree-tos --manual --preferred-challenges=dns -d '*.sandbox.xyz.net' -d sandbox.xyz.net
```
   * The default challenge HTTP is changed to DNS challenge, as we require wildcard certificates.
   * Create a DNS record in your DNS service of type TXT with host `_acme-challenge.mosip.xyz.net`, with the string prompted by the script.
  * Wait for a few minutes for the above entry to get into effect. Verify: 
    ```
    host -t TXT _acme-challenge.mosip.xyz.net
    ```
  * Press enter in the `certbot` prompt to proceed.
* Certificates are created in `/etc/letsencrypt` on your machine.

## Reload nginx after a renewal
When certbot renews a certificate, it writes the new one to `/etc/letsencrypt/live/`, but nginx keeps serving the old one until it reloads. Install a deploy hook: certbot runs every script in `/etc/letsencrypt/renewal-hooks/deploy/` after each successful `certbot renew`, for every certificate on the machine, including ones issued before the hook was added.
```
sudo mkdir -p /etc/letsencrypt/renewal-hooks/deploy
printf '#!/bin/sh\nsystemctl reload nginx\n' | sudo tee /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh >/dev/null
sudo chmod 0755 /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
```
Check that automatic renewal is enabled, and that renewal works:
```
systemctl list-timers | grep certbot
sudo certbot renew --dry-run
```
If `certbot.timer` isn't listed, enable it with `sudo systemctl enable --now certbot.timer`. The dry run fails for a certificate issued with `--manual`; see the note below.

> **Note:** A certificate issued with `--manual`, as above, can't renew on its own. `certbot renew`, which the timer runs, needs a new TXT record for each renewal and has no way to create it. Either:
> * on AWS with Route 53, use [renew_ssl_certs.sh](../utils/ssl_renewel_util/README.md), which renews with the Route 53 DNS plugin and reloads nginx; or
> * issue the certificate with your DNS provider's certbot plugin instead of `--manual`, so `certbot renew` can create the TXT record itself. For example, with Route 53:
>   ```
>   sudo apt install python3-certbot-dns-route53
>   sudo certbot certonly --agree-tos --dns-route53 --cert-name sandbox.xyz.net -d '*.sandbox.xyz.net' -d sandbox.xyz.net
>   sudo systemctl reload nginx
>   ```
>   The reload makes nginx pick up the certificate if this replaces an existing one. It does nothing harmful otherwise.
>   Other plugins: `python3-certbot-dns-cloudflare`, `python3-certbot-dns-google`, `python3-certbot-dns-digitalocean`, …

# SSL Certificate renewal
* **Certificate issued with a DNS plugin:** nothing to do. `certbot.timer` renews it about 30 days before it expires, and the deploy hook above reloads nginx.
* **On AWS with Route 53:** use [renew_ssl_certs.sh](../utils/ssl_renewel_util/README.md).
* **Certificate issued with `--manual`:** renew it in place before it expires by running the same command with the existing certificate's name. Answer certbot's prompts: choose to renew and replace the certificate if asked, then create the new TXT record.
  ```
  sudo certbot certonly --agree-tos --manual --preferred-challenges=dns --cert-name sandbox.xyz.net -d '*.sandbox.xyz.net' -d sandbox.xyz.net
  sudo systemctl reload nginx
  ```
  Deploy hooks only run for `certbot renew`, so reload nginx yourself here. Don't move `/etc/letsencrypt/live` aside or rename `-0001` directories by hand; that leaves duplicate certificates and renewal configs behind.
