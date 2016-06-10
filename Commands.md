
### Example 1:

```
# Build from Dockerfile
docker build -t test/cowsay-dockerfile .

# Run container
docker run test/cowsay-dockerfile
```


### Example 2:

```
# Remove stopped containers
docker rm -v $(docker ps -a -f status=exited | grep 'cowsay' |  | cut -d' ' -f 1)

# Run a redis container with name 'myredis'
 docker run --name myredis -d redis

# Run another container with the redis-cli
# --link : link 'mycontainer' to the new container and use  the 'redis' inside the new container
docker --rm -it --link myredis:redis redis /bin/bash


# Backup redis to a local volume
# --volumes-from : make the redis volume availabe to the debian cotainer
# -v : mount '/backup' on the container to $(pwd)/backup on the host VM. If host
#      path is not provided it is created inside /var/lib/docker/volumes
# copy /data/dump.rdb exposed via '--volumes-from' to /backup ($pwd)/backup
docker run --rm --volumes-from myredis -v $(pwd)/backup:/backup debian cp /data/dump.rdb /backup
```


### Example 3:

```
# Build container
docker build -t identidock .

# Pass an environment variable to container
docker run -e "ENV=DEV" -p 5000:5000 identidock


# Run container while exposing port <host-port>:<container-port>
docker run -d -p 5000:5000 identidock
```

```
# Bind mount source code dir on the host over the top of the one inside the container
# Overries the /app dir inside the container and will also be writable
# Format: HOST_DIR:CONTAINER_DIR
docker run -p 5000:5000 -v "$(pwd)"/app:/app identidock


# Check port bindings
docker port <container-name/id>
```



### Example 4:

```
# Running docker-compose
docker compose up


# Build an existing image
docker-compose build

# Run compose after build (Build)
docker-compose up -d
```


### Example 5:

```
docker run --name dnmonster amouat/dnmonster:1.0

docker run -p 5000:5000 -e "ENV=DEV" -v "$(pwd)"/app:/app --link dnmonster:dnmonster --name identidock identidock
```
