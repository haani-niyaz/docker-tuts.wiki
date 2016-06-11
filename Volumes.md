# Volume Crumbs

#### Example

Bind mount source code dir on the host over the top of the one inside the container.
In the example below it overrides the `/app` dir inside the container and will also be writable.

```
# Format: HOST_DIR:CONTAINER_DIR
docker run -p 5000:5000 -v "$(pwd)"/app:/app identidock
```

**NOTE:**
You need to mount volumes to see live code changes.