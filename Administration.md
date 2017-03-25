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

