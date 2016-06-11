## Code Changes

Execute `docker-compose build` to build new images when modifications are made to the `Dockerfile`. 

Execute `docker-compose up` to replace running containers. Note that `docker-compose` will preserve
any volumes from original containers which means databases and caches persist over containers.

**To stop and recreate containers do the following:**

`docker-compose up --force-recreate`

