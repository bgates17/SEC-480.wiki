# Milestone 12 - Docker Networking, Containers and Volumes

## Custom Bridge Networking
* docker network inspect bridge
### Docker Container
* docker container run -t -d --name nginx1 nginx:alpine
* Do above for gninx2 and nginx3
* docker container ls
* docker ps
* docker container inspect nginx
### IPs for nginx containers
* nginx1 = 172.17.0.2
* nginx2 = 172.17.0.3
* nginx3 = 172.17.0.4
* Gateway = 172.17.0.1
### Connect to nginx1
* docker container exec -it nginx1 ash
### Custom Bridge Network
* docker network create --driver bridge 480-bridge
* docker network inspect 480-bridge
### Create nginx4 on 480-bridge
* docker container run -it -d --name nginx4 --network 480-bridge nginx:alpine
* docker container inspect nginx4
* docker container exec -it nginx4 ash
* try to ping other network (172.17.0.2)
### Change networks over to 480-bridge for 1, 2, and 3
* docker network disconnect bridge nginx1
* docker network connect 480-bridge nginx1
* repeat for 2 and 3