# Setup html

copy `index.html` under path `/data/www/`
```
$ cd intro-to-nginx/lab1
$ sudo cp index.html /data/www/
```

backup the original `nginx.conf`
```
$ cd /usr/local/etc/nginx/
$ mv nginx.conf nginx.conf_backup
```

create a new `nginx.conf` file
```
$ touch nginx.conf
```

edit `nginx.conf`
```
events {
    
}

http {
    server {
        listen 8080;
        location / {
            root /data/www/;
        }
    }
}
```

save `nginx.conf` and reload nginx
```
$ nginx -s reload
```

### Run your program
open browser and enter `http://localhost:8080/index.html`

# Setup image folder

screen capture
```
$ screencapture -C ~/Desktop/myimage.png
$ sudo mv ~/Desktop/myimage.png /data/images/myimage.png
```

edit `nginx.conf`
```
events {
    
}

http {
    server {
        listen 8080;
        location / {
            root /data/www/;
        }
        location /images/ {
            root /data;
        }
    }
}
```

save nginx.conf and reload nginx
```
$ nginx -s reload
```

### Run your program
open browser and enter the url `http://localhost:8080/images/myimage.png`