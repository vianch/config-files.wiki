# 🐳 DOCKER

## Build container

```bash
sudo docker build -t huts-page:2.0.3 .
~~sudo docker~~ build -t mayday-api:1.0 .
sudo docker build -t mayday-api-develop -f .docker/api-develop/Dockerfile .
sudo docker build -t huts-storybook:1.0.1 -f .docker/develop/Dockerfile-dev .
sudo docker build -t 53west53-site:1.0.5 .
sudo docker build -t docker.pkg.github.com/vianch/vianch-site-2021/vianch-site:0.2.2 .
```

## Run container

```bash
sudo docker run -it -p 9000:3000 victormayday/mayday-landing-page
sudo docker run -d -p 3000:3000 mayday-landing-page
sudo docker run -d -p 3000:3000 victormayday/mayday-landing-page:release-1.0.3
sudo docker run -d -p 8881:8881 mayday-api-develop
sudo docker run -d -p 3000:3000 53west53-site:1.0.7
```

## Remove unused containers and images

```bash
sudo docker image prune -a
sudo docker container prune
docker system prune

// REMOVE SPECIFIC IMAGE
docker rmi fd484f19954f

// REMOVE ALL
docker system prune -a
```

## Stop container

```bash
sudo docker container stop c672089577f8
```

## List containers

```bash
sudo docker ps -a
sudo docker images
```

## Create a tag

```bash
sudo docker tag 53west53-site 53west53/53west53-site:1.0
```

## Rules to avoid downtime POLICIEs

```bash
sudo docker update --restart=always 481e0d67a8d4
sudo docker update --restart=on-failure <container ID or name>.
sudo docker run -d --name testing_restarts --restart always testing_restarts
sudo docker run -d --name testing_restarts --restart on-failure:5 testing_restarts
sudo docker run -d --name huts-page --restart always huts-page
sudo docker run -d -p 3000:3000 mayday-landing-page --restart on-failure:5 testing_restarts
sudo docker run -d -p 3000:3000 huts-page:2.0.3
sudo docker update --restart unless-stopped container_i
docker inspect 481e0d67a8d4
docker logs 88c0894fb40b
docker logs -f 88c0894fb40b

docker inspect --format='{{.HostConfig.RestartPolicy.Name}}' container_name/id

// Ejecuta comando dentro contenedor -it (i de interactive t de terminal) -d (detached)
docker exec -it 
```

## VOLUMENS -v Los volumenes son bidireccionales

```bash
docker run -d -v /Users/vianch/ejemplo/app/src:/app/src -p 3000:3000 docker0image
```

## Network multicontainers

```bash
docker network create network-name
docker run -d \
--network network-name --network-alias network-alias \ (network-alias es el alias de la ip)
-v todo-data:/var/lib/mysql \
-e MYSQL_ROOT_PASSWOR=secret
-e MYSQL_DATABASE-todos \
mysql:5.7

docker exec -it containernumber mysql -p

docker run -it --network network-name image-name
docker run -dp 3000:3000 --network network-name -e MYSQL_HOST=network-alias image-name:tag
```

## Docker compose multicontainers

```yaml
version: 3.7

services:
  # LA NETWORK SE CREA AUTOMATICAMENTE
	app:
		image: image-name
		ports:
			-3000:3000
		environment:
			MYSQL_HOST: network-alias

  # los network alias son los nombres de los servicios
	mysql:
		image: mysql:5.7
		volumes: 
			- ./mysql-data:/var/lib/mysql
		environment:
			MYSQL_ROOT_PASSWORD: secret
			MYSQL_DATABASE: todos
```

## **How do I SSH into a running container**

There is a docker exec command that can be used to connect to a container that is already running.

- Use `docker ps` to get the name of the existing container
- Use the command `docker exec -it <container name> /bin/bash` to get a bash shell in the container
- Generically, use `docker exec -it <container name> <command>` to execute whatever command you specify in the container.

CI SERVER

https://www.nodehispano.com/tutorials/ci-con-node-docker-github-digitalocean/

Serve statics and reverse proxy. 

```
location / {
        # First attempt to serve request as file, then
        # as directory, then fall back to proxy
        try_files $uri $uri/ @proxy;
    }
```

# Authentication

You'll need to have a 2-factor authentication app set up on your phone first. 

https://mherman.org/blog/node-with-docker-continuous-integration-and-delivery/

Docker nextjs

https://nextjs.org/docs/deployment

https://github.com/vercel/next.js/blob/canary/examples/with-docker/Dockerfile

```bash
# Install dependencies only when needed
FROM node:alpine AS deps
# Check https://github.com/nodejs/docker-node/tree/b4117f9333da4138b03a546ec926ef50a31506c3#nodealpine to understand why libc6-compat might be needed.
RUN apk add --no-cache libc6-compat
WORKDIR /app
COPY package.json yarn.lock ./
RUN yarn install --frozen-lockfile

# Rebuild the source code only when needed
FROM node:alpine AS builder
WORKDIR /app
COPY . .
COPY --from=deps /app/node_modules ./node_modules
RUN yarn build

# Production image, copy all the files and run next
FROM node:alpine AS runner
WORKDIR /app

ENV NODE_ENV production

# You only need to copy next.config.js if you are NOT using the default configuration
# COPY --from=builder /app/next.config.js ./
COPY --from=builder /app/public ./public
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./package.json

RUN addgroup -g 1001 -S nodejs
RUN adduser -S nextjs -u 1001
RUN chown -R nextjs:nodejs /app/.next
USER nextjs

EXPOSE 3000

CMD ["yarn", "start"]
```

DockerIgnore

```
Dockerfile
.dockerignore
node_modules
npm-debug.log
README.md
.next
```

```
build:
      context: .
      dockerfile: Dockerfile.dev
```

sudo docker push [[docker.pkg.github.com/53west53/53w53-site/53west53-site:1.0.4](http://docker.pkg.github.com/53west53/53w53-site/53west53-site:1.0.4)](http://docker.pkg.github.com/53west53/53w53-site/53west53-site:1.0.4)

https://steveholgado.com/nginx-for-nextjs/

https://www.youtube.com/watch?v=CsWoMpK3EtE

https://www.youtube.com/watch?v=Vjy2pkuUCn8

## Docker Compose

```bash
docker-compose -f docker-compose-develop.yml up -d
```

## DOCKER PORTAINER

```bash
#!/bin/sh
sudo docker pull portainer/portainer-ce:latest
sudo docker run -d -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce:latest
```

# **Adding a new application**

To create a new application we create a new Droplet running Ubuntu with Docker installed.Now we'll need to enable the tcp socket in Docker to make it available from the outside.We do this by creating the file `/etc/systemd/system/docker.service.d/override.conf`

```bash
[Service]
ExecStart=
ExecStart=/usr/bin/dockerd -H fd:// -H tcp://0.0.0.0:2375
```

and then restarting Docker.

```bash
$ systemctl daemon-reload
$ systemctl restart docker.service
$ systemctl status docker.service
```

New we need to add a new endpoint to Portainer, endpoints you've added tell Portainer which Docker environments to manage.

https://docs.docker.com/engine/install/linux-postinstall/