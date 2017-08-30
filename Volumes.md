# Volume Crumbs


## Types

### Host Volume

Bind mount source code dir on the host over the top of the one inside the container.
In the example below it overrides the `/app` dir inside the container and will also be writable.

```
# Format: HOST_DIR:CONTAINER_DIR
docker run -p 5000:5000 -v "$(pwd)"/app:/app identidock
```

**NOTE:**
You need to mount volumes to see live code changes.

### Managed Volumes

```
$ docker container run --volume /var/lib/cassandra/data --name cass-shared alpine echo Data Container

# Uses volume defintion from the cass-shared container
# /var/lib/cassandra/data points to host directory  
$ docker container run -d --volumes-from cass-shared --name cass1 cassandra:2.2

```


If you run `docker inspect cass-shared` you will see the following:

```
  "Mounts": [
            {
                "Type": "volume",
                "Name": "804ef668f1cc065f8ffd39920b07da5d3d9fdc0f1171fd2b868e2f77ad1da675",
                "Source": "/var/lib/docker/volumes/804ef668f1cc065f8ffd39920b07da5d3d9fdc0f1171fd2b868e2f77ad1da675/_data",
                "Destination": "/var/lib/cassandra/data",
                "Driver": "local",
                "Mode": "",
                "RW": true,
                "Propagation": ""
            }
```

the `source` path is the host directory path is mapped to the container `destination` path.


 Alternate using `docker volume create`:

```
$ docker volume create cass-shared
$ docker container run -d --volume cass-shared:/var/lib/cassandra/data  --name cass1 cassandra:2.2

```

#### Data-packed Volume Containers

You can seed volume data from the image layers. At container creation time the data 
is copied into the volume and is accessible to any container that uses the volume container.


```
$ docker container --name dpvc --volume /config dockerinaction/ch4_packed /bin/sh -c 'cp /packed/* /config'

$ docker container -rm --volumes-from dpvc alpine:latest ls -la /config

```

#### Polymorphic Container Pattern

Use volumes to inject different behaviours without modifying the underlying image.

```

# Create a 'tools' volume container
$ docker container run --name tools --volume /options dockerinaction/ch4_tools

# Share 'tools' volume with application
$ docker container run -d --name important_application --volumes-from tools dockerinaction/ch4_ia

# Inspect application from diagnostics available in 'tools' volume
$ docker exec important_application /operations/tools/diagnostics

```

## Misc Commands

Bind mount directory and make it read only:

```
$ docker container run -p 80:80 -v ~/files:/usr/local/apache2/htdocs/:ro httpd:latest
```