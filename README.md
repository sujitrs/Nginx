# Nginx
## Installation
```
sudo apt update
sudo apt install nginx
sudo systemctl start nginx
sudo systemctl enable nginx
```
## Configuration in reverse proxy
```
sudo nano /etc/nginx/sites-available/<<DOMAIN>>
sudo vi /etc/nginx/sites-available/<<DOMAIN>>
```
```
server {
    listen 80;
    listen [::]:80;
    server_name <<DOMAIN>> www.<<DOMAIN>>;
        location /<<RECEIVED-AS>> {
                proxy_pass <<FORWARD-TO>>;  # HTTP
                include proxy_params;

        }


}
```
```
sudo ln -s /etc/nginx/sites-available/<<DOMAIN>> /etc/nginx/sites-enabled/
```
## Test config
```
sudo nginx -t
```
## Restart nginx
```
sudo systemctl restart nginx
```
## Install ssl via certbot
```
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d <<DOMAIN>> -d www.<<DOMAIN>>
```
## Renew ssl via certbot
```
sudo certbot renew --dry-run
```






