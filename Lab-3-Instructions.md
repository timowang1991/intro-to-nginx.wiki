# Setup `nginx.conf`

```
$ vi /usr/local/etc/nginx/nginx.conf
```

and edit the conf file like below
```
events {
    
}

http {
    upstream mylocalhosts {
        server localhost:9998;
        server localhost:9999;
    }

    server {
        listen 8080;
        location / {
            proxy_pass http://mylocalhosts;
        }
    }
}
```

reload nginx
```
$ nginx -s reload
```

# Run your program
## Command window 1
```
$ cd lab3/web-app/
$ npm i

$ PORT=9998 node server.js
```

## Command window 2
```
$ cd lab3/web-app/
$ PORT=9999 node server.js
```

## Command window 3
```
# try repeating this command faster to observe load balance
$ curl http://localhost:8080
```
or

```
$ sh load_balance_test.sh
```

# Edit `weight` in your nginx.conf

```
events {
    
}

http {
    upstream mylocalhosts {
        server localhost:9998 weight=2;
        server localhost:9999 weight=1;
    }

    server {
        listen 8080;
        location / {
            proxy_pass http://mylocalhosts;
        }
    }
}
```