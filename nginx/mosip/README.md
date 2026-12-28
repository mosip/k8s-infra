# NGINX Reverse Proxy Setup
## Introduction
* Nginx is used as a reverse proxy to direct traffic into the cluster via two channels - public and internal.
* The internal channel is front-ended by Wireguard. 
* The traffic is directed to NodePort of respective Ingress gateways (Istio). 
* The Nginx runs on a separate node that has access to public Internet and connects to services via nodeport.
![](../../docs/_images/on-prem-nginx-wiring.png)
## Prerequisites
* [Ansible](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html).
* Provision one VM for Nginx, or multiple VMs for high avaiability like Nginx Plus.
* OS: Debian based. Recommended Ubuntu Server.
* [SSL certificates](../../docs/wildcard-ssl-certs-letsencrypt.md).
* Make sure this Nginx node has two network interfaces:
    *  Public: Facing public Internet. _(Only required when accessing APIs over Intenet)_.
    *  Private: Must be on the same subnet as cluster nodes/machines.  Wireguard connects to this interface. 
* Command-line utilities:
  * `bash`
  * `sed`
* Create ansible `hosts` file for nginx nodal details.
  ```
  mv hosts.ini.sample hosts.ini
  ```
* Nginx machine details are updated in `hosts.ini`.
## Installation
* Enable ufw and open the required ports, using **either** Ansible **or** the manual commands below.
  * **With Ansible** (from a machine that can reach this node):
    ```ansible
    ansible-playbook -i hosts.ini nginx_ports.yaml
    ```
  * **Manually** (on this node), with the same rules as `nginx_ports.yaml`:

    | Port | Used for | Allowed on |
    |---|---|---|
    | 22 | SSH (`OpenSSH`) | All interfaces |
    | 443 | Public and internal HTTPS | All interfaces |
    | 9000 | MinIO | All interfaces |
    | 5432 | Postgres (stream) | Internal IP only |
    | 61616 | ActiveMQ (stream) | Internal IP only |

    ```bash
    NGINX_INTERNAL_IP="<internal-ip-of-this-node>"   # the same IP you give install.sh
    sudo apt install -y ufw
    # Allow SSH FIRST, or enabling ufw cuts off your session.
    sudo ufw allow OpenSSH
    sudo ufw allow 443/tcp                                          # public + internal HTTPS
    sudo ufw allow 9000/tcp                                         # MinIO
    sudo ufw allow proto tcp to $NGINX_INTERNAL_IP port 5432        # Postgres (stream), internal interface only
    sudo ufw allow proto tcp to $NGINX_INTERNAL_IP port 61616       # ActiveMQ (stream), internal interface only
    sudo ufw --force enable
    sudo ufw status numbered
    ```
  * On a cloud VM (for example AWS), the security group must allow the same ports. ufw is an extra layer on the VM; it doesn't replace the security group.
  * If `sudo ufw allow OpenSSH` says the profile is unknown (openssh-server not installed from the Ubuntu package), use `sudo ufw allow 22/tcp`.
* Configure nginx.conf and install nginx. 
  ```bash
  sudo ./install.sh
  ```
  `install.sh` prompts for each value, unless it is already set as a `cluster_*` environment variable for the root process. Ubuntu 26.04 ships `sudo-rs` as `sudo`. It ignores `sudo -E` (`preserving the entire environment is not supported, '-E' is ignored`), so exported values don't reach the script and it prompts for every value. To run without prompts, export the `cluster_*` variables and pass them explicitly:
  ```bash
  sudo env $(env | grep '^cluster_' | xargs) ./install.sh
  # or name each variable: sudo --preserve-env=cluster_env_domain,cluster_nginx_internal_ip,... ./install.sh
  ```
  Check the certificate paths carefully. `cluster_nginx_certs` is `fullchain.pem` and `cluster_nginx_cert_key` is `privkey.pem`; if both point to `fullchain.pem`, `nginx -t` fails with `cannot load certificate key ... No supported data to decode`.
## Post installation
* After installation check Nginx status:
  ```
  sudo systemctl status nginx
  ```
* Only after complete testing and checks enable [public access](../../docs/public-access.md).
## Uninstall
* purge nginx-common to remove all the nginx related dependencies.
  ```
  sudo apt purge nginx nginx-common
  ```
## Troubleshooting
* Issue with `ngx_stream_module` on Ubuntu Server 24.04
  * When deploying Nginx on Ubuntu Server 24.04, you may encounter an error related to `ngx_stream_module.so`, as shown below:
    ```bash
    sudo nginx -t
    ```
  * Output:
  ```
  2024/05/27 10:23:47 [emerg] 5702#5702: dlopen() "/usr/share/nginx/modules/ngx_stream_module.so" failed (/usr/share/nginx/modules/ngx_stream_module.so: cannot open shared object file: No such file or directory) in /etc/nginx/nginx.conf:5
  nginx: configuration file /etc/nginx/nginx.conf test failed
  ```
  * Resolution
    * To resolve the `ngx_stream_module` issue on Ubuntu Server 24.04, follow these steps:
    * Install `nginx-extras` package
      * If the `ngx_stream_module` is not included in your current Nginx installation, install it by installing the `nginx-extras` package:
        ```bash
        sudo apt-get install nginx-extras
        ```
  * Verify Configuration:
    ```bash
    sudo nginx -t
    ```
  * If the configuration test passes without errors, restart Nginx to apply any changes:
    ```bash
    sudo systemctl restart nginx
    ```
