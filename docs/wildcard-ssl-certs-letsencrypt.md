# SSL Certificates with Let's Encrypt

MOSIP's nginx node serves a wildcard certificate (`*.<domain>` and `<domain>`) from Let's Encrypt. Wildcard certificates need the DNS-01 challenge.

## Certificate policy
These settings match the nginx TLS policy (TLS 1.3 only, post-quantum hybrid key exchange; see [mosip/infra#605](https://github.com/mosip/infra/issues/605)):

| Setting | certbot flag | Why |
|---|---|---|
| ECDSA key | `--key-type ecdsa` | No RSA certificate |
| P-384 curve | `--elliptic-curve secp384r1` | certbot's default is P-256 |
| All-ECDSA chain | `--preferred-chain "ISRG Root X2"` | Let's Encrypt's default chain ends at ISRG Root X1, which is RSA |

> **Older clients:** the ISRG Root X2 chain only works for clients whose trust store was updated after about 2022. If a client you need doesn't trust ISRG Root X2, leave out `--preferred-chain` and issue the certificate again. The certificate stays P-384, and the chain goes back to ISRG Root X1.
>
> Check a Java client's trust store with: `keytool -list -cacerts | grep -i isrgrootx2`

## Install certbot
```bash
sudo apt update
sudo apt install -y certbot python3-certbot-dns-route53
certbot --version
```
Install the DNS plugin for your DNS provider. `python3-certbot-dns-route53` is for AWS Route 53; see [certbot's DNS plugins](https://eff-certbot.readthedocs.io/en/stable/using.html#dns-plugins) for others.

## Option A: Route 53 DNS plugin (recommended)
certbot creates and removes the DNS challenge record itself, so the certificate can renew without anyone involved.

Don't add `--dns-route53-propagation-seconds`: certbot 2.x ignores it and certbot 4.0 (Ubuntu 26.04) rejects it. The plugin waits until Route 53 reports the change as applied.

**Prerequisite:** the nginx VM needs Route 53 access, through an EC2 instance IAM role (preferred) or AWS credentials. The required IAM permissions are listed in the [SSL renewal util README](../utils/ssl_renewel_util/README.md#required-iam-permissions).

1. **Test against Let's Encrypt staging first.** Staging has much higher rate limits; production allows only 5 certificates per week for the same set of names. Staging certificates are signed by test roots that browsers don't trust. On staging, the root that stands in for ISRG Root X2 is `(STAGING) Bogus Broccoli X2`.
   ```bash
   D=sandbox.xyz.net
   sudo certbot certonly --staging \
     --dns-route53 \
     --cert-name $D -d "*.$D" -d "$D" \
     --key-type ecdsa --elliptic-curve secp384r1 \
     --preferred-chain "(STAGING) Bogus Broccoli X2" \
     --non-interactive --agree-tos -m <email>
   ```
   Check it as described in [Verify the certificate](#verify-the-certificate), then delete it before issuing the real one, because a staging certificate can't be turned into a production one:
   ```bash
   sudo certbot delete --cert-name $D
   ```
2. **Issue the production certificate:**
   ```bash
   sudo certbot certonly \
     --dns-route53 \
     --cert-name $D -d "*.$D" -d "$D" \
     --key-type ecdsa --elliptic-curve secp384r1 \
     --preferred-chain "ISRG Root X2" \
     --non-interactive --agree-tos -m <email>
   ```
3. Set up [renewal](#renewal).

The certificate is written to `/etc/letsencrypt/live/<domain>/` (`fullchain.pem` and `privkey.pem`). The nginx `install.sh` asks for these paths.

## Option B: Manual DNS challenge
Use this only if your DNS provider has no certbot plugin. **A certificate issued this way can't renew automatically:** someone has to repeat these steps before it expires, every time.

```bash
D=sandbox.xyz.net
sudo certbot certonly --manual --preferred-challenges=dns \
  --cert-name $D -d "*.$D" -d "$D" \
  --key-type ecdsa --elliptic-curve secp384r1 \
  --preferred-chain "ISRG Root X2" \
  --agree-tos -m <email>
```
* certbot shows a value to publish. Create a DNS `TXT` record for `_acme-challenge.<domain>` with that value.
* Wait a few minutes, then check the record is visible:
  ```bash
  host -t TXT _acme-challenge.$D
  ```
* Press Enter in the certbot prompt to continue.

Add `--staging` to try this first, as in Option A.

## Verify the certificate
```bash
D=sandbox.xyz.net
L=/etc/letsencrypt/live/$D

# Key: expect id-ecPublicKey, 384 bit, ASN1 OID: secp384r1
sudo openssl x509 -in $L/cert.pem -noout -text | grep -E "Public Key Algorithm|Public-Key|ASN1 OID"

# Chain: subject and issuer of each certificate. Expect the last issuer to be
# ISRG Root X2 (or "(STAGING) Bogus Broccoli X2" on staging).
sudo openssl crl2pkcs7 -nocrl -certfile $L/fullchain.pem | openssl pkcs7 -print_certs -noout

# Settings certbot reuses on every renewal
sudo grep -E "server|key_type|elliptic_curve|preferred_chain" /etc/letsencrypt/renewal/$D.conf
```
Once nginx serves the certificate, check what clients actually receive:
```bash
openssl s_client -connect <nginx-ip>:443 -servername api.$D -showcerts </dev/null 2>/dev/null | grep -E '^ *[0-9]+ [sia]:'
```

## Renewal
Let's Encrypt certificates last 90 days or less. Renew in place: **don't move or rename anything under `/etc/letsencrypt/live/`**. Doing that creates duplicate `-0001` certificates and leaves renewal configs that no longer match, which breaks automatic renewal.

### Reload nginx after every renewal
nginx keeps serving the old certificate until it reloads. Install a deploy hook; certbot runs it after every successful renewal, for every certificate:
```bash
sudo install -m 0755 /dev/stdin /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh <<'EOF'
#!/bin/sh
systemctl reload nginx
EOF
```

### Automatic renewal (Option A certificates)
Use one of these:
* **certbot's own timer.** The Ubuntu certbot package installs `certbot.timer`, which renews certificates about 30 days before they expire, using the settings saved in `/etc/letsencrypt/renewal/<domain>.conf`. Check it is active, and test a renewal:
  ```bash
  systemctl list-timers | grep certbot
  sudo certbot renew --dry-run --run-deploy-hooks
  ```
* **The [SSL renewal util](../utils/ssl_renewel_util/README.md)** (AWS Route 53). It renews the certificate nginx actually serves, applies the certificate policy above, and sends Slack notifications.

After a renewal, check that the saved settings still match the [certificate policy](#certificate-policy):
```bash
sudo grep -E "key_type|elliptic_curve|preferred_chain" /etc/letsencrypt/renewal/*.conf
```
Expected: `key_type = ecdsa`, `elliptic_curve = secp384r1`, `preferred_chain = ISRG Root X2`.

### Moving an existing certificate to the policy
A certificate issued before the [certificate policy](#certificate-policy) (for example P-256, or the default chain) doesn't change by itself. `certbot.timer` renews it about 30 days before expiry with its saved settings, so it stays P-256, and the SSL renewal util never reaches its own window. Renew it once with the policy:
```bash
sudo certbot renew --cert-name <cert-name> --force-renewal --new-key \
  --key-type ecdsa --elliptic-curve secp384r1 --preferred-chain "ISRG Root X2"
```
`<cert-name>` is the directory name under `/etc/letsencrypt/live/`. `--new-key` is needed if the certificate was saved with `reuse_key = True`, because certbot won't change the curve of a reused key otherwise. certbot saves the new settings, and the deploy hook reloads nginx. Then check the saved settings as above, and what nginx serves (see [Verify the certificate](#verify-the-certificate)) before relying on automatic renewal. For an Option B certificate, run the `certbot certonly --manual ...` command again with the same `--cert-name` instead.

### Manual renewal (Option B certificates)
Run the same `certbot certonly --manual ...` command with the same `--cert-name`. certbot updates the existing certificate in place, and the deploy hook reloads nginx.
