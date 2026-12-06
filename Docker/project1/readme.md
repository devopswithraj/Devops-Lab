#  2 tier app

1. flask app that connect to a db using a environment variable DB_LINK
-> # DB_LINK = postgresql://app_user:Admin1234@localhost:5432/flaskapp


2. i need a postgres database -> local db container 


# steps 
# Custom docker network allows container to communicate each otehr using container names.
# The DNS network updates from default bridge to the defined docker network
1. run the database locally

```bash
docker network create 2tier
```
# Running postgress container with the container name as postgress(for communication) and defined network.
# port exposed localport:hostport
# '-d' is the image name
```bash
docker run  \
--name postgres \
--network 2tier \
-e POSTGRES_PASSWORD=Myadminpassword \
-e POSTGRES_USER=my_admin \
-e POSTGRES_DB=mydb \
-p 5432:5432 \
-d postgres

````
# DB link is to link postgress database with app created from the baseline python image
```bash

DB_LINK="postgresql://my_admin:Myadminpassword@localhost:5432/mydb"

```
# App container run with DB link to connect APP with postgress

# run the container 

```bash
docker run -td  \
--network 2tier  \
-p 8000:8000  \
-e DB_LINK="postgresql://my_admin:Myadminpassword@postgres:5432/mydb" \
 app:2.0 
```

# To persisit data, use persistent volume across the lifecyslce of the data

############ part 2 with voulmes

#  2 tier app

# cretae docker volume
```bash
docker volume create 2tier-data
```

```bash
docker run \
  --name postgres \
  --network 2tier \
  -e POSTGRES_PASSWORD=Myadminpassword \
  -e POSTGRES_USER=my_admin \
  -e POSTGRES_DB=mydb \
  -v 2tier-data:/var/lib/postgresql/data \
  -p 5432:5432 \
  -d postgres:17

````

```bash

DB_LINK="postgresql://my_admin:Myadminpassword@localhost:5432/mydb"

```

# run the container 

```bash
docker run -td  \
--network 2tier  \
-p 8000:8000  \
-e DB_LINK="postgresql://my_admin:Myadminpassword@postgres:5432/mydb" \
 app:3.0 
```