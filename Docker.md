### Prerequisites 

- Software Requirements
  - [Docker](https://www.docker.com/) 
    - Tested/recommended with docker >= 1.5.0
  - [Docker Compose](https://github.com/docker/compose)
    - Tested with docker-compose 1.1.0

### Starting things up
Navigate to /data/server/docker and run the following:
```
docker-compose up -d
```
Make sure to copy the password displayed on first run (displayed in Step 2) . This password is unique and is only displayed once. You will be unable to access your king-phisher server without it. 

Insert Screenshot Here

### Shutting down the server
```
docker-compose stop
```
### Connecting

- You can connect through the king-phisher client on hostserverip:4022 with http on port 80.
  - Note: If you are connecting through the client on the host server, you will need to connect through the docker interface ip. 
- The default username is 'kingphisher' and password is generated on the first run (See above).