# Herramientas y extras

## Docker para linux

### Para Ubuntu

https://www.docker.com/docker-ubuntu

### Para Mint

http://linuxbsdos.com/2016/12/13/how-to-install-docker-and-run-docker-containers-on-linux-mint-1818-1/

## Instalar docker-compose

En linux Mint:
>sudo apt install docker-c

# MongoDB

Comandos de https://hub.docker.com/_/mongo/

> sudo docker pull mongo

> sudo docker run --name some-mongo -d mongo

Para poder ejecutar cualquier programa que utilice una base de datos de MongoDB, debemos tener el demonio `mongod` corriendo.
Para poder ejecutarlo, usando docker:
## Ejecuciones

### Ejecutar el demonio `mongod`

    docker run -d -p 27017:27017 --name mongodb dockerfile/mongodb

### Ejecutar el demonio `mongod` w/ persistent/shared directory

    docker run -d -p 27017:27017 -v <db-dir>:/data/db --name mongodb dockerfile/mongodb

### Ejecutar el demonio `mongod` w/ HTTP support

    docker run -d -p 27017:27017 -p 28017:28017 --name mongodb dockerfile/mongodb mongod --rest --httpinterface

### Ejecutar el demonio `mongod` w/ Smaller default file size

    docker run -d -p 27017:27017 --name mongodb dockerfile/mongodb mongod --smallfiles

### Ejecutar la shell `mongo`

    docker run -it --rm --link mongodb:mongodb dockerfile/mongodb bash -c 'mongo --host mongodb'

# Mongoose

##Documentación y bibliografía

https://github.com/cesanta/mongoose/blob/master/examples/examples.mk
https://github.com/cesanta/mongoose/tree/master/examples/simplest_web_server
https://github.com/cesanta/mongoose
https://docs.cesanta.com/mongoose/master/#/overview/
https://mongodb.github.io/mongo-cxx-driver/mongocxx-v3/installation/

# Json Server

Documentación en https://github.com/clue/docker-json-server

> docker run -d -p 9090:80 -v <path absoluto>/articles.json:/data/db.json clue/json-server

Navegar a localhost:9090


#TODO

* Hacer que el ejecutable se cree en la raíz del proyecto