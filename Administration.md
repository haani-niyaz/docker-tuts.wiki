## Admin Crumbs

### Remove stopped containers
`$ docker rm -v $(docker ps -a -f status=exited | grep '<container-name>' |  | cut -d' ' -f 1)`

### Restart policies

Restart flags:
- `no` (default)
- `always` (always restart when container exits)
- `on-failure:<max-retry>` (Restart on only failure with maximum number of retries)

Example:
`$ docker run -d --restart=always centos echo done`


### Running docker from a different partition

`$ docker daemon -g /your/custom/path`

**NOTE:** This will not transfer the images and containers from previously run docker daemon.


### Debugging docker communication

```
# Create a proxy socket to listen on with socat
# UNIX-LISTEN is used to listen on a unix socket
# UNIX-CONNECT is used to connect to the docker socket

$ sudo socat -v UNIX-LISTEN:/tmp/dockerapi.sock \
> UNIX-CONNECT:/var/run/docker.sock &
```

Example of running docker commands via the socket proxy:

```
$ sudo docker -H unix:///tmp/dockerapi.sock ps -a 

> 2017/03/25 08:45:37.820884  length=83 from=0 to=82
GET /_ping HTTP/1.1\r
Host: docker\r
User-Agent: Docker-Client/17.03.0-ce (linux)\r
\r
< 2017/03/25 08:45:37.821347  length=200 from=0 to=199
HTTP/1.1 200 OK\r
Api-Version: 1.26\r
Docker-Experimental: false\r
Server: Docker/17.03.0-ce (linux)\r
Date: Sat, 25 Mar 2017 08:45:37 GMT\r
Content-Length: 2\r
Content-Type: text/plain; charset=utf-8\r
\r
OK> 2017/03/25 08:45:37.821627  length=105 from=83 to=187
GET /v1.26/containers/json?all=1 HTTP/1.1\r
Host: docker\r
User-Agent: Docker-Client/17.03.0-ce (linux)\r
\r
< 2017/03/25 08:45:37.821961  length=1098 from=200 to=1297
HTTP/1.1 200 OK\r
Api-Version: 1.26\r
Content-Type: application/json\r
Docker-Experimental: false\r
Server: Docker/17.03.0-ce (linux)\r
Date: Sat, 25 Mar 2017 08:45:37 GMT\r
Content-Length: 907\r
\r
[{"Id":"3e92b3b83c2b110f19986d8662be0113d03eecea080bed7241c8dc8c83844b78","Names":["/example1"],"Image":"todo:todo","ImageID":"sha256:fc61039f8f7a33f3b13d3c45396f8a7804d
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS                                              NAMES
3e92b3b83c2b        todo:todo           "npm start"         37 minutes ago      Up 37 minutes       0.0.0.0:32768->8000/tcp, 0.0.0.0:32769->8000/tcp   example1

```


### Run docker within host PID namespace

`$ docker run --pid host busybox:latest ps`


### Get container ID

`$ docker container ls --latest --quiet`


### Stopping containers

Only use the `docker container rm -f` command if the container must be stopped in the standard 30 secs stop time.