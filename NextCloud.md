Overview
========

Some of the most-used hosted software platforms include productivity suites (file hosting/syncing, office/document editing software, photo management, etc.). Whether it be Google Docs/Drive/Photos, Microsoft Office/OneDrive/Photos, etc. there are a lot of options out there. Businesses and consumers alike use these platforms every day... but what if you don't really trust Google or Microsoft to handle your personal data and documents? For those who like to self-host things [NextCloud](https://nextcloud.com/) is probably the best open-source self-hosted platform that bundles all of these features.

## Prerequisites

For the purposes of this guide we'll be setting NextCloud up using Docker so you will at minimum need:

  * A computer/server, virtual machine, or other system to bring up the stack
  * Docker with the Compose plugin

NextCloud has a couple options for its database backend. The simple/default way is to just use SQLite, but for the sake of showing something a little more robust we'll go through setting it up with a separate database using MariaDB.

## Running with Compose

Of all the manageable ways to set up NextCloud docker compose might be the best way to get started here. Go ahead and set up a directory to work from and copy the compose file below:

```sh
# Make a place to work from
mkdir lab-guides && cd lab-guides

# Make the needed paths
mkdir -p nextcloud/{dbdata,data,secrets}

# Generate some passwords and secure them
pwgen -snc 30 1 > nextcloud/secrets/db_root.secret
pwgen -snc 30 1 > nextcloud/secrets/db_nc.secret
pwgen -snc 30 1 > nextcloud/secrets/admin.secret
chmod -R 600 nextcloud/secrets

vim docker-compose.yml  # or another editor if you prefer :D
```
Now go ahead and copy the compose file (or add the contents to an existing compose file):
`docker-compose.yml`
```yml
secrets:
  nextcloud_db_root:
    file: "./nextcloud/secrets/db_root.secret"
  nextcloud_db_nc:
    file: "./nextcloud/secrets/db_nc.secret"
  nextcloud_admin:
    file: "./nextcloud/secrets/admin.secret"

services:
  nextcloud-mariadb:
    image: "mariadb:10.10"
    container_name: "nextcloud-mariadb"
    secrets:
      - "nextcloud_db_root"
      - "nextcloud_db_nc"
    command: "--transaction-isolation=READ-COMMITTED --binlog-format=ROW"
    environment:
      MARIADB_ROOT_PASSWORD_FILE: "/run/secrets/nextcloud_db_root"
      MARIADB_DATABASE: "nextcloud"
      MARIADB_USER: "nc"
      MARIADB_PASSWORD_FILE: "/run/secrets/nextcloud_db_nc"
    volumes:
      - "${PWD}/nextcloud/dbdata:/var/lib/mysql"
    restart: "unless-stopped"

  nextcloud:
    image: "nextcloud:apache"
    container_name: "nextcloud"
    secrets:
      - "nextcloud_db_nc"
      - "nextcloud_admin"
    environment:
      MYSQL_HOST: "nextcloud-mariadb"
      MYSQL_DATABASE: "nextcloud"
      MYSQL_USER: "nc"
      MYSQL_PASSWORD_FILE: "/run/secrets/nextcloud_db_nc"
      NEXTCLOUD_ADMIN_USER: "admin"
      NEXTCLOUD_ADMIN_PASSWORD_FILE: "/run/secrets/nextcloud_admin"
    volumes:
      - "${PWD}/nextcloud/data:/var/www/html"
    ports:
      - "8080:80/tcp"
    depends_on:
      - "nextcloud-mariadb"
    restart: "unless-stopped"
```
Now go ahead and bring up the services:
```sh
$ docker compose up -d
```