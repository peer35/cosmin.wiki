## Infrastructure
The website runs in Docker on a virtual server on the VU campus running Ubuntu 20. The application runs using 3 docker containers:
- `cosmin-db` a PostgreSQL 14 database, https://hub.docker.com/_/postgres. This contains the tables used by Blacklight and the ActiveRecord store for the admin pages.
- `solr` a SOLR 8 instance, https://hub.docker.com/_/solr. Note: to keep memory usage down this also runs the cores of 2 other Blacklight sites running on the same server.
- `cosmin-app` runs the Ruby on  Rails app. Built from https://github.com/peer35/cosmin/

Relevant docker-compose:
```yaml
version: '3'  
networks:  
  default:  
    external:  
      name: bl-network # create with docker network create bl-network  
  
services:  
  solr:  
    container_name: ${SOLR_HOST}  
    restart: always  
    image: solr:8  
    environment:  
      SOLR_JAVA_MEM: "-Xms512m -Xmx512m"  
    #ports:  
    #  - "8985:8983"    volumes:  
      - /docker/solr/data:/var/solr/data  
      - /docker/solr/configsets:/opt/solr/server/solr/configsets  
    entrypoint:  
      - bash  
      - "-c"  
      - "precreate-core ${SOLR_CORE_BNPP} /opt/solr/server/solr/configsets/${SOLR_CORE_BNPP};  
         precreate-core ${SOLR_CORE_SEARCHBLOCKS} /opt/solr/server/solr/configsets/${SOLR_CORE_SEARCHBLOCKS};  
         precreate-core ${SOLR_CORE_COSMIN} /opt/solr/server/solr/configsets/${SOLR_CORE_COSMIN};  
         exec solr -f"  


  cosmin-app:  
    container_name: cosmin-app  
    restart: always  
    build:  
      context: ../cosmin  
      args:  
        - APP_USER_UID=${COSMIN_USER_UID}  
        - APP_USER_GID=${COSMIN_USER_GID}  
    user: ${COSMIN_USER_UID}:${COSMIN_USER_GID}  
    depends_on:  
      - cosmin-db  
      - solr  
    environment:  
      DB_USER: ${DB_USER_COSMIN}  
      DB_PW: ${DB_PW_COSMIN}  
      DB_HOST: ${DB_HOST_COSMIN}  
      DB_NAME: ${DB_NAME_COSMIN}  
      RAILS_ENV: production  
      SITE_NAME: database.cosmin.nl  
      SECRET_KEY_BASE: ${SECRET_KEY_BASE_COSMIN}  
      SOLR_URL: http://${SOLR_HOST}:8983/solr/${SOLR_CORE_COSMIN}  
      #puma workers and threads  
      WEB_CONCURRENCY: 1  
      RAILS_MAX_THREADS: 5  
    volumes:  
      - /docker/cosmin/log:/usr/src/app/log  
    ports:  
      - "3013:3000"  
  
  cosmin-db:  
    container_name: ${DB_HOST_COSMIN}  
    image: postgres:14  
    restart: always  
    environment:  
      POSTGRES_PASSWORD: ${DB_PW_COSMIN}  
      POSTGRES_USER: ${DB_USER_COSMIN}  
      POSTGRES_DB: ${DB_NAME_COSMIN}  
      PGDATA: /var/lib/postgresql/data/pgdata  
    volumes:  
      - /docker/cosmin/db:/var/lib/postgresql/data
```

NGINX config:
```nginx
server {
        server_name database.cosmin.nl;

    # Allow access to the ACME Challenge for Let's Encrypt
    location ^~ /.well-known/acme-challenge {
      allow all;
      alias /var/www/acme;
    }

    location / {
        #irritating indexers
        deny 54.36.148.0/24;
        deny 54.36.149.0/24;

        proxy_connect_timeout 1800;
        proxy_read_timeout 1800;
        proxy_send_timeout 1800;
        send_timeout 1800;
        proxy_intercept_errors off;
        proxy_http_version 1.1;
        proxy_set_header        Host            $host;
        proxy_set_header        X-Real-IP            $remote_addr;
        proxy_set_header        X-Forwarded-For            $proxy_add_x_forwarded_for;
        proxy_set_header        X-Forwarded-Proto            $scheme;
        proxy_pass http://localhost:3013;

    }
        # redirect server error pages to the static page /50x.html
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }

        access_log /var/log/nginx/access_cosmin.log;
        error_log /var/log/nginx/error_cosmin.log;


    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/database.cosmin.nl/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/database.cosmin.nl/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot


    if ($scheme != "https") {
        return 301 https://$host$request_uri;
    } # managed by Certbot


}

server {
    if ($host = database.cosmin.nl) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


        listen 80;
        server_name database.cosmin.nl;
        listen [::]:80;
    return 404; # managed by Certbot


}
```
## Basic structure
### Front-end
#### Blacklight
- Base is the open source app "blacklight", https://github.com/projectblacklight/blacklight. This basically is a user-friendly faceted search on a SOLR index. Note we are still running on Blacklight version 6.
-
- SOLR. The schema.xml and solconfig.xml can be found here:
https://github.com/peer35/cosmin/tree/master/solr/conf

- The basic mapping between the SOLR index and the Search interface can be found in:
https://github.com/peer35/cosmin/blob/master/app/controllers/catalog_controller.rb

### Back-end
- Custom rails active records application. 
We have 2 types of records:
- `record` and `instrument` 
The 2 have a `has_and_belongs_to_many` relation defined in
https://github.com/peer35/cosmin/blob/master/app/models/record.rb 
and 

https://github.com/peer35/cosmin/blob/master/app/models/instrument.rb

- All records are stored in the postgres database. On create/update/delete of an instrument or record a job to update the SOLR index is queued. 
- It's also possible to reindex all records from the database.

### Database


## SOLR index

## Functional flow
### Add systematic review records
- Gather systematic reviews in Endnote
- Export the references from Endnote as a RIS file.
- Upload the RIS file in the COSMIN database using the "Upload new" form on the [[Documentation#All records page]]
	- A basic check on DOI and Titles is done to avoid duplicates.
	- New records will be added with status "new". 

### Update systematic review records
- Filter the records on status on the [[Documentation#All records page]]
	- "New" means added from a RIS file.
	- "In review", updated but not yet indexed for the front-end
	- "Published", searchable in the front-end (=indexed in SOLR)
- Click Edit to update the record.
- Add categories and instruments to the review record on the [[Documentation#Record edit form]]
        - Add instruments by typing and selecting from the type-ahead list. [[Documentation#Add instrument]]
	- If an instrument is new add it first, then connect it to the record.
	- Set the record to status "in review" to indicate it is being worked on.
- Once a record is done set the status to "published", this will trigger a SOLR update, after some time the systematic review will be searchable on the front-end. 

- All updates to records are also stored as a "version" making it possible to revert to a previous version by clicking on the link on the [[Documentation#Record edit form]].

### Create and update instruments
- Go to the [[Documentation#Instrument list]]
- Click "new instrument" to create a new instrument record, or find an existing instrument in the list and click "Edit"
- Make changes on the [[Documentation#Edit instrument form]]
	- On update of an instrument an update to all connected "systematic review records" (if any) in the SOLR index is queued. The connected records are shown at the bottom of the form.

### Delete instruments
- Go to the [[Documentation#Instrument list]]
- Click "delete" on the instrument row to delete
	- The "delete" link will only be shown for instruments not connected to a systematic review record.

# Screenshots
### All records page
![Pasted image 20230322094509](https://user-images.githubusercontent.com/5236397/226875484-e86d7a4b-6bdc-4efc-b3ca-5f697ff87ac0.png)

### Record edit form
![Pasted image 20230322094928](https://user-images.githubusercontent.com/5236397/226876006-1f2a50c6-b9fd-4511-8aae-3c8c426034b7.png)
![Pasted image 20230322094615](https://user-images.githubusercontent.com/5236397/226876067-a8a4f614-0ad4-4d9f-827a-0425d3c3614f.png)
![Pasted image 20230322094642](https://user-images.githubusercontent.com/5236397/226876105-b6e40665-6812-4683-a994-6b816d5dc91a.png)
![Pasted image 20230322094706](https://user-images.githubusercontent.com/5236397/226876160-9a9aa6e7-081e-4044-953a-fd9d7b5f9db2.png)
![Pasted image 20230322094730](https://user-images.githubusercontent.com/5236397/226876216-04d68202-7f8c-4639-b4a2-4da8ce8f548a.png)
#### Add instrument
![image](https://user-images.githubusercontent.com/5236397/226877057-74b00e6e-5985-4982-83cf-4f5d9f833693.png)

### Instrument list
![Pasted image 20230322095133](https://user-images.githubusercontent.com/5236397/226876513-38a80762-8a53-42f9-a4e7-dc2fb9d483d8.png)

### Edit instrument form
![Pasted image 20230322095230](https://user-images.githubusercontent.com/5236397/226876617-21e9bf25-34f3-4ac9-a134-198d6bc284d4.png)

