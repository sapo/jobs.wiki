# Sapo Interview Projects
## Python and Django

Simple Django Login and Registration - an example of Django project with basic user functionality.


## Requirements
`Docker`

`Docker Compose`

## Project Setup
Clone the repository into your local machine: https://github.com/sapo/jobs/tree/python-with-django

Run the following command in the docker folder (`docker/python`) to build image:

`docker build --no-cache -t "sapo_python_with_django" .`


Run the following command in the docker folder to start the container (`docker/`)

`docker-compose up -d sapo_python`

Open up a http://localhost:8001 to access the project