# LEMP STACK
A simple docker LEMP stack that can be paired with web-projects to quickly
set up a development environment for web application development


It isn't great, but I *tried* to make it simple enough for myself to start with.


## Core Parts:
- Docker for quick deployment.
- nginx for website hosting
- MariaDB for database
- PHP for scripting


## Configuration
Each piece has a folder that contains their dockerfile, as well as different
configurations that are specific for that particular application.

- nginx will copy the entire /configs/ directory and use it in entirety
- php will take development usually, unless you specify otherwise (by commenting / uncommenting the php volume)
    - This really just uses the default .ini files, and the differences are specified near the top of the files...
- Mariadb configuration is mostly about *what tables do I want to initialize with the server*
    - Username, password, and database name can be configured in the compose.yaml, though.


