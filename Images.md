# Image Crumbs


## Union File System

### Formal Definition

> found a new information about layers: When Docker mounts the rootfs, it starts read-only, as in a traditional Linux boot, but then, instead of changing the file system to read-write mode, it takes advantage of a union mount to add a read-write file system over the read-only file system. In fact there may be multiple read-only file systems stacked on top of each other. We think of each one of these file systems as a layer

### Informal Definition


When you run a container from a docker image it creates a writable layer on top.

The base or root file system is provided by the image. This file system is implemented with something called the Union File System.

The union file system is made up of layers. Each time a change is made, it is recorded in a new layer which is added on top of the previous layer.

If a file does not exist in the top layer, the read will continue to look 
through each layer (top-down) until it is found or not found.

When you make modifications to an existing file, it is copied onto the writable top most layer, before the change is made.


## Images and Versions

When running the docker build command the `-t` option allows you to give the '**image**' name and '**version**'.

`docker build -t 'identidock:1.0' .`

**NOTE:** 
Docker will use the `latest` tag if none is given.





## Tag, push, and pull your image

The following link clearly explains how to tag and push images to DockerHub.

https://docs.docker.com/linux/step_six/

**Example:**

```
# Build a versioned image
docker build -t "identidock:0.1" .

# Create an alias to the image in the DockerHub namespace in the form of <username>/<repository-name>
# If you remove image identidock:0.1 it will also remove hniyaz/identidock:0.1 (locally)
docker tag identidock:0.1 hniyaz/identidock:0.1


# Verify new image
docker images

REPOSITORY                          TAG                 IMAGE ID            CREATED             SIZE
hniyaz/identidock                   0.1                 a1e9b2032fff        5 minutes ago       687.4 MB


# Login to DockerHub
docker login --username=hniyaz --email=xxxx


# Push
docker push hniyaz/identidock:0.1
```


