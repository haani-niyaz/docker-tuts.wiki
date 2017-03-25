# Networking Crumbs

#### What is the difference between `EXPOSE` in a Dockerfile and publish when you run the container?

If you `EXPOSE` a port, the service in the container is not accessible from outside Docker, but from inside other Docker containers. So this is good for inter-container communication.

If you `EXPOSE` and `-p` a port, the service in the container is accessible from anywhere, even outside Docker.

If you do `-p`, but do not `EXPOSE`, Docker does an implicit `EXPOSE`. This is because if a port is open to the public, it is automatically also open to other Docker containers. Hence `-p` includes `EXPOSE`

[Referenced here](http://stackoverflow.com/questions/2276572/how-do-you-do-block-comment-in-yaml)


#### Check port bindings
`docker port <container-name/id>`

### How to use `docker --port`?
`docker -p <host-port>:<container-port> --name blog tutum/wordpress`
