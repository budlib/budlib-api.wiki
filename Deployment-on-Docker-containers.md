## Using docker compose

You can run the BudLib API with a single command using docker compose

```
$ docker compose -f docker/docker-compose.yml up -d
```

To tear it down

```
$ docker compose -f docker/docker-compose.yml down
```

## Using multiple containers

Or if you like, spin up the BudLib API using step-by-step approach

#### Database setup

1. Create a Docker network

   ```
   $ docker network create budnetwork
   ```

2. Pull the latest `budlib-mysql` image from Docker Hub

   ```
   $ docker pull zbhavyai/budlib-mysql:1.0.0
   ```

3. Run the `budlib-mysql` image

   ```
   $ docker run -d -it --network budnetwork -e MYSQL_ROOT_PASSWORD=root --name budlib-mysql zbhavyai/budlib-mysql:1.0.0
   ```

#### API setup

1. Pull the latest `budlib-api` image from Docker Hub

   ```
   $ docker pull zbhavyai/budlib-api:1.0.0
   ```

2. Run the `budlib-api` image

   ```
   $ docker run -d -it -p 8080:8080 --network budnetwork --name budlib-api zbhavyai/budlib-api:1.0.0
   ```
