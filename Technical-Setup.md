[kcapp](https://github.com/kcapp) consists of multiple parts, each connected together. The main parts are

`Frontend (views & routes)` => `Backend` => `Database`

Originally the frontend was written using `pug`, but a process to migrate away from this is currently ongoing.

### Frontend
[Frontend](https://github.com/kcapp/frontend) contains two parts:
1. Frontend written using [MarkoJS](https://markojs.com/)
	* All the code for can be found in the [src](https://github.com/kcapp/frontend/tree/master/src) directory
2. A Node webserver, running [Express](https://expressjs.com/)
	* Express contains all [routes](https://github.com/kcapp/frontend/tree/master/routes), which gives each page available for the frontend

Frontend communicates with the Express webserver, which again send requests to the Backend
The Node part is also running a [socket.io](https://socket.io/) server, which is used to push scores etc.

### Backend
[Backend](https://github.com/kcapp/api) is written using [Golang](https://golang.org/)
This is a API containing endpoints to start matches, create players, insert scores, get statistics etc. Basically all operations to manipulate data in the database

### Database
[Database](https://github.com/kcapp/database) is running [MySQL](https://www.mysql.com/)


# Development Getting Started
Since there are multiple parts required to get started with development, which can be daunting at first look, a [simple script](https://github.com/kcapp/services/blob/master/installer.sh) has been created to speed up this process.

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
