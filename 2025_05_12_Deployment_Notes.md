# Intro
This django app is deployed to <https://culinary.gracehopper.center/>. This wiki page is documentation about how that all works.

# Background

## Docker

[Docker](https://www.docker.com/) is a very popular open source system for deploying applications. The core concept of docker is the "container" - a container includes our Django app and everything that is necessary to run it (Python code, all of our pip-installed packages, even the operating system). This makes it easy to move the entire app from one server to another, and controls all the variables. The benefit of using Docker is that we shouldn't ever have to worry about "it works on my machine" issues.

One nice thing about this setup is that containers are isolated from each-other. If one container crashes, it doesn't impact anything else that might be happening on the machine.

### Dockerfile

This is a file called 'Dockerfile' (no extension) in our repo. It contains the instructions to turn the code in our repo into a Docker container. It includes instructions like pip install'ing everything in our requirements.txt file (so it's important that we keep that file up to date!)

### Github Package Repository

Our docker container is a file that we create and publish so that anyone can use it, using an official system that Github maintains. [You can see our Docker containers here](https://github.com/orgs/ACCDjangoGirls/packages)

### Docker Compose

Our project actually includes a few Docker containers - one for Django and the other for our database. [Docker Compose](https://docs.docker.com/compose/) is a program that runs on top of Docker containers that orchestrates several containers working together. To actually deploy our app on the server, we use a Docker Compose file that looks a lot like the sample file in our repo called docker-compose.yml (that one is just an example, see the note under Deployment for a summary of differences).

## Gunicorn

[Gunicorn](https://gunicorn.org/) is the production web server that we use to run our Django app. When we `runserver` locally, we're using the Django's development server, which is lightweight and easy to use, but does not have a lot of security and load-handling features that we need for production (you've probably seen this message when you run  your django app locally: "WARNING: This is a development server. Do not use it in a production setting. Use a production WSGI or ASGI server instead."). Gunicorn is the production server. It handles all traffic going into/out of Django. Gunicorn actually launches a few different copies of our Django app and automatically load-balances between them. Gunicorn talks to Django via the [WSGI](https://wsgi.readthedocs.io/en/latest/). Our Dockerfile sets up Gunicorn and the WSGI inside of our container.

### Whitenoise

One annoying thing about Gunicorn is that it doesn't handle static files. There are a lot of best practices about static files that usually involve setting up an entirely-separate application to host them. [Whitenoise](https://whitenoise.readthedocs.io/en/stable/) is a convenient Django plugin that handles all this for us.


## PostgreSQL

For local development, our database is [Sqlite](https://sqlite.org/index.html), a very convenient and light-weight database that is just a single file on your computer (we've all deleted and recreated this file in the development process). Sqlite is great for simple development, but it doesn't work great on production servers where it needs to be able to handle lots of concurrent users.

For production, we're using [PosgreSQL](https://www.postgresql.org/), an advanced, open source database. Postgres is distributed as its own Docker container.

Our docker compose file sets an environment variable that tells Django's settings.py to use Postgresql. When you run the django app outside of Docker Compose, it still uses sqlite.

## Caddy

Gunicorn handles web requests that are made for Django, but we're running two different Django projects (and a separate static website) all on the same machine. We need a web server that handles all of the communication with the outside internet, and routes incoming traffic to the appropriate application. The web server that we chose for this project is called [Caddy](https://caddyserver.com/). Among other things, Caddy handles encryption for HTTPS traffic (which can be annoying to handle with other webservers like Apache or Nginx).

Caddy lives outside of the Docker ecosystem - it's running as a daemon process on our webserver, and configured via a text file at `/etc/caddy/Caddyfile`

# Continuous Integration

Our github repo is configured to automatically detect every time that a new commit is made to main (i.e. by merging a pull request). When that happens, Github runs a script in our repo at .github/workflows/build-and-upload.yml - it executes our Dockerfile and uploads the resulting container to the Github Package Repository. 

Note that this takes a few minutes. When it's finished, the green success check-mark appears on the repo homepage.

One interesting consequence of this is that we get nice containerize snapshots of how our project has been developed. [You can see all of the old versions of our container here](https://github.com/ACCDjangoGirls/culinary_webapp/pkgs/container/culinary_webapp%2Facc-culinary-webapp/versions)

# Deployment

## On Production
This part is manual for now, and only @MrJonesAPS has the right permissions. 

The docker compose file is almost exactly the same as the example one in this repo, except:
- instead of building locally, it includes this line: `image: ghcr.io/accdjangogirls/culinary_webapp/acc-culinary-webapp:latest
`
- The Postgres passwords are changed to something other than 'testpasswordpleasechange'

While we're in active deployment, our database schema has been frequently changing. To make this process easy, we've gitignore'd the entire migrations folder. We're manually running `makemigrations` and `migrate` every time we want to deploy the server. This wipes the entire database, so we'll need to rethink this process once we move to true production.

For now, here's how we do it:
```
docker compose down -v
docker compose pull
docker compose up -d
```
Then we open a shell into the Django container with: `docker compose exec web bash`. Once we have a shell into the container, we run:
```
python manage.py makemigrations
python manage.py migrate
python mange.py loaddata fixture
```

This code turns off all the containers and destroys all their data, incluidng data in volumes, pulls the latest version of the container from the github package repo, and then restarts the containers (in daemon mode so that they will continue to run after you log out), rebuilds the database, and reloads our fixture data.

## Locally

You can still run this code in a development server by saying `python3 manage.py runserver`. If you want to test out this docker deployment process locally, you'll need docker installed, and you'll need to add a `docker-compose.override.yml` file that builds 
from a local version of the code instead of using the Github package repo. Ask @MrJonesAPS for this!

# Troubleshooting Tips

- To read Caddy's log: `sudo journalctl -u caddy -n 50`
- To read Docker logs (only works if you've cd'd to /srv/culinary_app):  `docker compose logs db` or `docker compose logs web`

## Thanks

This deployment process was a ton of work. Thanks to Matt and Marin for putting a lot of work into it!