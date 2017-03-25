## Admin Crumbs

### Remove stopped containers
`docker rm -v $(docker ps -a -f status=exited | grep '<container-name>' |  | cut -d' ' -f 1)`

### Restart policies

Restart flags:
- `no` (default)
- `always` (always restart when container exits)
- `on-failure:<max-retry>` (Restart on only failure with maximum number of retries)

Example:
`docker run -d --restart=always centos echo done`


### Running docker from a different partition

`docker daemon -g /your/custom/path`

**NOTE:** This will not transfer the images and containers from previously run docker daemon.

