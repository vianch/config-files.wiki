# 🚚 Run Locally

Install

```bash
sudo apt update
sudo apt install nginx
sudo ufw app list
sudo ufw allow 'Nginx HTTP'
sudo ufw status
sudo ufw enable
systemctl status nginx
sudo systemctl stop nginx
sudo systemctl start nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo systemctl disable nginx
sudo systemctl enable nginx

sudo chmod -R 755 /var/www/your_domain
```

In the the server, run: 

```bash
sudo /etc/init.d/nginx start
sudo /etc/init.d/nginx restart
sudo nginx -s reload
sudo systemctl restart nginx
```

File to edit nginx config:

```bash
/etc/nginx/sites-available
```

TO enable site

```bash
sudo ln -s /etc/nginx/sites-available/default /etc/nginx/sites-enabled/
```

Serve statics and reverse proxy. 

```bash
location / {
        # First attempt to serve request as file, then
        # as directory, then fall back to proxy
        try_files $uri $uri/ @proxy;
    }
```

NextJs configuration

```bash
server {
      listen 80;
      listen [::]:80;
			server_name _;	
			location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                #try_files $uri $uri/ =404;
                #proxy_pass http://localhost:3000/marketing;
                # reverse proxy for next server
                proxy_pass http://localhost:3000;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection 'upgrade';
                proxy_set_header Host $host;
                proxy_cache_bypass $http_upgrade;
        }

				location /_next {
                proxy_pass http://localhost:3000/_next;
        }

        location /_next/static {
                proxy_pass http://localhost:3000/_next/static;
        }

        location /static {
                proxy_ignore_headers Cache-Control;
                proxy_cache_valid 60m;
                proxy_pass http://localhost:3000/static;
        }

				error_page 404 /404;

        location = /404 {
                proxy_pass http://localhost:3000/404;
        }
}
```

// SEE ALL HDD

**df** -h -x tmpfs -x devtmpfs

sudo df --human-readable --print-type

### 

// SEE APACHE PROBLEMS

`sudo tail -100 /var/log/apache2/error.log`

sudo tail -100 /var/log/apache2/error.log

### ADD PASSWORD TO NGINX DOMAIN

```bash
sudo sh -c "echo -n '53w53dev:' >> /etc/nginx/.htpasswd"
sudo sh -c "openssl 53w532023 -apr1 >> /etc/nginx/.htpasswd"

cat /etc/nginx/.htpasswd
# Output
# sammy:$apr1$wI1/T0nB$jEKuTJHkTOOWkopnXqC1d1

sudo apt-get update
sudo apt-get install apache2-utils

sudo htpasswd -c /etc/nginx/.htpasswd sammy
sudo htpasswd /etc/nginx/.htpasswd another_user

cat /etc/nginx/.htpasswd
# Output
# sammy:$apr1$lzxsIfXG$tmCvCfb49vpPFwKGVsuYz.
# another_user:$apr1$p1E9MeAf$kiAhneUwr.MhAE2kKGYHK.

# Configure Nginx Password Authenticatio
sudo nano /etc/nginx/sites-enabled/default

server {
    listen 80 default_server;
    listen [::]:80 default_server ipv6only=on;

    root /usr/share/nginx/html;
    index index.html index.htm;

    server_name localhost;

    location / {
        try_files $uri $uri/ =404;
    }
}

server {
    listen 80 default_server;
    listen [::]:80 default_server ipv6only=on;

    root /usr/share/nginx/html;
    index index.html index.htm;

    server_name localhost;

    location / {
        try_files $uri $uri/ =404;
        auth_basic "Restricted Content";
        auth_basic_user_file /etc/nginx/.htpasswd;
    }
}

sudo service nginx restart
```

### **Creating Your Custom Error Pages**

We will put our custom error pages in the `/usr/share/nginx/html`
 directory where Ubuntu’s Nginx sets its default document root. We’ll make a page for 404 errors called `custom_404.html`
 and one for general 500-level errors called `custom_50x.html`
. You can use the following lines if you are just testing. Otherwise, put your own content in these locations:

```bash
echo "<h1 style='color:red'>Error 404: Not found :-(</h1>" | sudo tee /usr/share/nginx/html/custom_404.html
echo "<p>I have no idea where that file is, sorry.  Are you sure you typed in the correct URL?</p>" | sudo tee -a /usr/share/nginx/html/custom_404.html
echo "<h1 style='color:red'>Error 401: Unauthorized :-(</h1>" | sudo tee /usr/share/nginx/html/custom_401.html
echo "<p>I have no idea the username and password, sorry.  Are you sure you typed the correct credentials?</p>" | sudo tee -a /usr/share/nginx/html/custom_401.html
echo "<h1>Oops! Something went wrong...</h1>" | sudo tee /usr/share/nginx/html/custom_50x.html
echo "<p>We seem to be having some technical difficulties. Hang tight.</p>" | sudo tee -a /usr/share/nginx/html/custom_50x.html
```

**Configuring Nginx to Use your Error Pages**

```bash
sudo nano /etc/nginx/sites-enabled/default

server {
        listen 80 default_server;
        listen [::]:80 default_server ipv6only=on;

        . . .

        error_page 404 /custom_404.html;
        location = /custom_404.html {
                root /usr/share/nginx/html;
                internal;
        }
}

server {
        listen 80 default_server;
        listen [::]:80 default_server ipv6only=on;

        . . .

        error_page 404 /custom_404.html;
        location = /custom_404.html {
                root /usr/share/nginx/html;
                internal;
        }

        error_page 500 502 503 504 /custom_50x.html;
        location = /custom_50x.html {
                root /usr/share/nginx/html;
                internal;
        }

        location /testing {
                fastcgi_pass unix:/does/not/exist;
        }
}

sudo nginx -t

sudo service nginx restart
```