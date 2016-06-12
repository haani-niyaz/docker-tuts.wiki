# Image Crumbs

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


