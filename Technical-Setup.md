[kcapp](https://github.com/kcapp) consists of multiple parts, each connected together. The main parts are

`Frontend (views & routes)` => `Backend` => `Database`

### Frontend
[Frontend](https://github.com/kcapp/frontend) contains two parts:
1. Frontend written using [MarkoJS](https://markojs.com/)
	* All the code for can be found in the [src](https://github.com/kcapp/frontend/tree/master/src) directory
2. A Node webserver, running [Express](https://expressjs.com/)
	* Express contains all [routes](https://github.com/kcapp/frontend/tree/master/routes) for each page

Frontend communicates with the Express webserver, which again send requests to the Backend
The Node part is also running a [socket.io](https://socket.io/) server, which is used to push scores etc.

### Backend
[Backend](https://github.com/kcapp/api) is written using [Golang](https://golang.org/)
This is a API containing endpoints to start matches, create players, insert scores, get statistics etc. Basically all operations to manipulate data in the database

### Database
[Database](https://github.com/kcapp/database) is running [MySQL](https://www.mysql.com/)

# Quick Start
The simplest way to get up and running is via `Docker`, see the [Docker Section](https://github.com/kcapp/frontend/wiki/Docker) for more information

# Development Getting Started
Since there are multiple parts required to get started with development, which can be daunting at first look, a [simple script](https://github.com/kcapp/services/blob/master/installer.sh) has been created to speed up this process

Running this for the first time will do the following
1. Confirm all prerequisites are met
2. Create a new `database` running in `Docker`
3. Run database `migrations`, and populate with required data
4. Setup the `api`
5. Setup the `frontend`
6. Create simple startup scripts
7. Optionally start everything

### Prerequisites
The following prerequisites must be installed before running the script
`git`, `go`, `node`, `npm`, `docker`, `docker-compose`, `mysqlsh`, `goose`


#### Installing `docker`
Full Guide https://docs.docker.com/install/linux/docker-ce/ubuntu/

#### Installing `goose`
1. `go get -u github.com/pressly/goose/cmd/goose`
2. Make sure `$GOPATH/bin` is on your $PATH!

Full Guide https://github.com/pressly/goose#install

#### Installing `mysqlsh`
1. Download https://dev.mysql.com/downloads/file/?id=487007
2. `sudo dpkg -i mysql-apt-config_0.8.13-1_all.deb`
3. `sudo apt-get update`
4. `sudo apt-get install mysql-shell`

Full Guide https://docs.oracle.com/cd/E17952_01/mysql-5.7-en/installing-mysql-shell-linux-quick.html
