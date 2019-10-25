# Setup proxy_pass for https://tw.yahoo.com

open and edit `nginx.conf`
```
events {
    
}

http {
    server {
        listen 80;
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
open browser and enter url `http://localhost:80`

# Setup proxy_pass for tw.news.yahoo.com and tw.tv.yahoo.com
open and edit `nginx.conf`
```
events {
    
}

http {
    server {
        listen 80;
        location /news {
            rewrite /news(.*) /$1 break;
            proxy_pass https://tw.news.yahoo.com;
        }
        location /tv {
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
open browser and enter url `http://localhost:80/news` or `http://localhost:80/tv`