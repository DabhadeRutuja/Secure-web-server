
#Problem
A small shop needs a website with encrypted access and limited open services.

#solution
-Nginx web server
-HTTPS with a self-signed certificate
-firewalld (SSH and HTTPS)
-SSH key login,password login disabled

## Tools Used
- RHEL 10 on VirtualBox
- Nginx
- OpenSSL
- firewalld
- OpenSSH

## Steps

### 1. Install software
```bash
sudo dnf install -y nginx openssl nano
```

### 2. Create the web page
```bash
sudo mkdir -p /var/www/site
echo '<h1>MY SHOP</h1>' | sudo tee /var/www/site/index.html
sudo restorecon -R /var/www/site
```

### 3. Create a self-signed certificate
```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -subj '/CN=localhost' -keyout /etc/pki/tls/private/site.key -out /etc/pki/tls/certs/site.crt
```

### 4. Configure and start Nginx
Copy `site.conf` to `/etc/nginx/conf.d/`, then run:
```bash
sudo nginx -t
sudo systemctl enable nginx
sudo systemctl restart nginx
```

### 5. Configure the firewall
```bash
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --permanent --remove-service=cockpit
sudo firewall-cmd --reload
```

### 6. VirtualBox port forwarding (NAT)
| Name  | Host Port | Guest Port |
|-------|-----------|------------|
| https | 8443      | 443        |
| ssh   | 2222      | 22         |

### 7. SSH key login
On Windows, create a key and add the public key to the server's `~/.ssh/authorized_keys`. After testing key login, disable password login on the server:
```bash
echo 'PasswordAuthentication no' | sudo tee /etc/ssh/sshd_config.d/00-keys.conf
sudo sshd -t && sudo systemctl reload sshd
```

## Testing
- `https://localhost:8443` shows **MY SHOP**
- SSH with the key logs in successfully
- SSH without the key shows `Permission denied`

## Problems I Solved
- Wrong VM date caused an SSL error: synced time with NTP
- Repository 403 error: registered the system again
- No bridged Wi-Fi adapter: used NAT port forwarding

## What I Learned
Linux package management, web server setup, HTTPS, firewall rules, SSH security and troubleshooting.

## Output
![Website output](ScreenShot01.jpg)



