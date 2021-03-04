## Installation Guide

Network Configuration: 

```yaml
network:
ethernets:
 ens160:
  dhcp4: no
  addresses:
  - 10.0.5.12/24
  gateway4: 10.0.5.2
  nameservers:
   addresses: [10.0.5.5]
version: 2
```

First, create a directory to store the necessary files. 

`mkdir my_owncloud`

Create a docker-compose.yml file:

```yml
version: '2.1'

volumes:
  files:
    driver: local
  mysql:
    driver: local
  backup:
    driver: local
  redis:
    driver: local

services:
  owncloud:
    image: owncloud/server:10.0.7
    restart: always
    ports:
      - 8080:80
    depends_on:
      - db
      - redis
    environment:
      - OWNCLOUD_DOMAIN=localhost
      - OWNCLOUD_DB_TYPE=mysql
      - OWNCLOUD_DB_NAME=owncloud
      - OWNCLOUD_DB_USERNAME=<DATABASE USERNAME>
      - OWNCLOUD_DB_PASSWORD=<DATABASE PASSWORD>
      - OWNCLOUD_DB_HOST=db
      - OWNCLOUD_ADMIN_USERNAME=admin
      - OWNCLOUD_ADMIN_PASSWORD=admin
      - OWNCLOUD_MYSQL_UTF8MB4=true
      - OWNCLOUD_REDIS_ENABLED=true
      - OWNCLOUD_REDIS_HOST=redis
    healthcheck:
      test: ["CMD", "/usr/bin/healthcheck"]
      interval: 30s
      timeout: 10s
      retries: 5
    volumes:
      - files:/mnt/data

  db:
    image: webhippie/mariadb:latest
    restart: always
    environment:
      - MARIADB_ROOT_PASSWORD=owncloud
      - MARIADB_USERNAME=<DATABASE USERNAME>
      - MARIADB_PASSWORD=<DATABASE PASSOWRD>
      - MARIADB_DATABASE=owncloud
      - MARIADB_MAX_ALLOWED_PACKET=128M
      - MARIADB_INNODB_LOG_FILE_SIZE=64M
    healthcheck:
      test: ["CMD", "/usr/bin/healthcheck"]
      interval: 30s
      timeout: 10s
      retries: 5
    volumes:
      - mysql:/var/lib/mysql
      - backup:/var/lib/backup

  redis:
    image: webhippie/redis:latest
    restart: always
    environment:
      - REDIS_DATABASES=1
    healthcheck:
      test: ["CMD", "/usr/bin/healthcheck"]
      interval: 30s
      timeout: 10s
      retries: 5
    volumes:
      - redis:/var/lib/redis
```

The key things in this docker-compose file to note are:

ports: `8080:80` is the configuration that redirects port 8080 when browsing to the server to 80 when connected to the host. 
database username and password: create a database username and password and use them at `<DATABASE USERNAME>` and `<DATABASE PASSWORD>`

To start the application, use the following command: 

`docker-compose up -d`

This command will start the application and `-d` will run the containers in the background.

Then, nagivate to `http://hostname:8080` and log into ownCloud with `admin/admin`.