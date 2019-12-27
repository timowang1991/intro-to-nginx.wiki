# Setup proxy_pass for https://tw.yahoo.com

open and edit `nginx.conf`
```
events {
    
}

http {
    server {
        listen 8080;
        location / {
            proxy_pass https://tw.yahoo.com;
        }
    }
}
```

save `nginx.conf` and reload nginx
```
$ nginx -s reload
```

### Run the program
open browser and enter url `http://localhost:8080`

# Setup proxy_pass for tw.news.yahoo.com and tw.sports.yahoo.com
open and edit `nginx.conf`
```
events {
    
}

http {
    server {
        listen 8080;
        location /news {
            rewrite /news(.*) /$1 break;
            proxy_pass https://tw.news.yahoo.com;
        }
        location /sports {
            rewrite /sports(.*) /$1 break;
            proxy_pass https://tw.sports.yahoo.com;
        }
    }
}
```

save `nginx.conf` and reload nginx
```
$ nginx -s reload
```

### Run the program
open browser and enter url `http://localhost:8080/news` or `http://localhost:8080/sports`