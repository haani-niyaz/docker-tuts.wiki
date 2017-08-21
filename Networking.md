# Networking Crumbs

### What is the difference between `EXPOSE` in a Dockerfile and publish `-p` when you run the container?

If you `EXPOSE` a port, the service in the container is not accessible from outside Docker, but from inside other Docker containers. So this is good for inter-container communication.

If you `EXPOSE` and **publish** a port with `-p` in the `docker run` command, the service in the container is accessible from anywhere, even outside Docker.

If you use **publish** with `-p`, but do not `EXPOSE`, Docker does an implicit `EXPOSE`. This is because if a port is open to the public, it is automatically also open to other Docker containers. Hence `-p` includes `EXPOSE`.

[Referenced here](http://stackoverflow.com/questions/2276572/how-do-you-do-block-comment-in-yaml)


#### Check port bindings
`docker port <container-name/id>`

### How to use `docker --port`?
`docker -p <host-port>:<container-port> --name blog tutum/wordpress`


### Run a redis container with name 'myredis'
`docker run --name myredis -d redis`


### Run another container with the redis-cli
```
# --link : link 'myredis' to the new container and use  the 'redis' as the name inside the new container
docker --rm -it --link myredis:redis redis /bin/bash
```

Another example:

`docker run  --name wordpress-mysql -e MYSQL_ROOT_PASSWORD=password -d mysql`

`docker run --name wordpress --link wordpress-mysql:mysql -p 80:80  -d wordpress`


#### Retain container's bash history

Append commands you run inside a container to the host's `~/.bash_history` file

```
docker run -e HIST_FILE=/root/.bash_history \
-v $HOME/.bash_history:/root/.bash_history \
-ti ubuntu /bin/bash
```