## Administration

### Remove stopped containers
`docker rm -v $(docker ps -a -f status=exited | grep '<container-name>' |  | cut -d' ' -f 1)`

