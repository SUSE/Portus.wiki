This page describes some handy tips about running Portus on development mode.

## Virtualization

### Docker

It is possible to use `docker-compose` to spin up a small development/demo environment. The environment consists of two Docker containers linked together:

* **web**: this is the container running Portus. It's based on the [official rails](https://registry.hub.docker.com/_/rails/) Docker image.
* **db**: this is the container running the database required by Portus. It's based on the [official mariadb](https://registry.hub.docker.com/_/mariadb/) Docker image.

First of all ensure you have [docker-compose](https://www.docker.com/docker-compose) installed. Then do:

```
$ docker-compose up
```

This will:
  * Download the `rails` Docker image from the Docker Hub.
  * Build the `web` Docker image.
  * Download the `mariadb` docker image from the Docker Hub.
  * Start the `db` container and link it against a running insitance of the `web` container.

The next step is to create Portus' database:

```
$ docker-compose run web rake db:create
```

Then populate the database by running Rails' migrations (**note well:** this might need to be done from time to time, when new migrations are added):

```
$ docker-compose run web rake db:migrate
```

Now everything is ready to be used. Portus' UI will be accessible on [http://localhost:3000](http://localhost:3000).

#### Demo

[![asciicast](https://asciinema.org/a/23185.png)](https://asciinema.org/a/23185)

### Vagrant

This project contains a Vagrant based development environment which consists of three nodes:

* `registry.test.lan`: this is the node running the next generation of the Docker registry.
* `portus.test.lan`: this is the node running portus itself.
* `client.test.lan`: a node where latest version of Docker is installed

All the nodes are based on openSUSE 13.2 x86\_64. VirtualBox is the chosen provisioner.

Port 80 of the `portus` node is forwarded to port 5000 of the machine running the hypervisor. This makes possible to access Portus' web interface from the development laptop.

At the same time all the Portus' checkout is shared inside of all the boxes under the `/vagrant` path. That makes possible to develop portus on your laptop and have the changes automatically sent to the `portus` box.

**Note well:** this is just a development environment. Portus is running with `RAILS_ENV` set to `development`. The communication between all the nodes is not protected by SSL.