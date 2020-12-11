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

## Networking and Exposed Ports
### Remove Containers
* docker container rm -f nginx1 nginx2 nginx3 nginx4
* docker container ls
### New Exposed Container on Port 80
* docker container run -it -d --name nginx-exposed --publish 80:80 --network 480-bridge nginx:alpine
* sudo netstat -tupan : grep :::80
* Browse to "super5" on browser to see if nginx page shows up
### Exposed Container Using Host Network
* docker rm -f nginx-exposed
* docker container run -it -d --name nginx-exposed --network host nginx:alpine
* sudo netstat -tupan | grep :::80
* docker rm -f nginx-exposed
### Wordpress Time
* docker network create --driver bridge 480-wordpress
* docker network ls
* docker container run --detach --tty --interactive --name mysql1 --network 480-wordpress --env MYSQL_ROOT_PASSWORD=(password) --env MYSQL_DATABASE-wordpress --env MYSQ:_USER=wordpress --env MYSQL_PASSWORD=(password) MySQL:5.7
* docker container run --detach --tty --name wp1 --network 480-wordpress --publish 80:80 --env WORDPRESS_DB_HOST=mysql1:3306 --env WORDPRESS_DB_NAME=wordpress --env WORDPRESS_DB_USER=wordpress --env WORDPRESS_EB_PASSWORD=(password) Wordpress
* Browse to "super5" on chrome
### Clean Up
* docker container rm -f wp1
* docker container rm -f mysql1
* docker system prune -a
## Docker Compose and Volumes
### Create Script
* Create a script called docker-compose.yml (found in code) using data from containers above
### Run Script
* On super5 type "docker-compose up -d"
* Create a blog post on WordPress
### Docker Volume
* docker volume prune
* docker volume ls
* docker volume inspect docker_mysql-data
* docker network inspect docker_default
### Bring Down Docker and Back Up
* docker-compose down
* docker system prune -a
* docker volume ls
* docker-compose up -d
### Bind-Mount
* docker-compose down
* docker system prune -a
* cd ~/
* mkdir bind-mount
* cd bind-mount/
* echo $(hostname) - $(whoami) > index.html
* cd ..
* docker container run --detach --name apache1 --publish 80:80 -v /home/ben-adm/bind-mount:/usr/local/apache2/htdocs/ httpd
* Browse to super5 on google
### Bind-Mount with Nginx
* docker container run --detach --name nginx --publish 8080:80 -v /home/ben-adm/bind-mount:/usr/share/nginx/html nginx
