# Linking Basics


### Run a redis container with name 'myredis'
`docker run --name myredis -d redis`

### Run another container with the redis-cli
```
# --link : link 'myredis' to the new container and use  the 'redis' as the name inside the new container
docker --rm -it --link myredis:redis redis /bin/bash
```