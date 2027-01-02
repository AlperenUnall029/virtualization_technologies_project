# Docker Containerization Project

## Overview

This section demonstrates containerization using Docker Desktop and an Ubuntu-based Docker image. An Nginx web server was configured and deployed inside a Docker container.

## Environment

- **Platform:** Docker Desktop
- **Base Image:** Ubuntu
- **Docker Image:** nginx-web-backup:v1
- **Container Name:** docker-project
- **Web Server:** Nginx
- **Port Mapping:** 8080:80

## Implementation

- Created a Docker image based on Ubuntu.
- Installed and configured the Nginx web server.
- Created and started a Docker container named `docker-project`.
- Configured port mapping to access the Nginx server through port 8080 on the host machine.
- Verified the Nginx configuration using `nginx -t`.
- Tested web server accessibility using `curl`.

## Verification

The Nginx configuration test completed successfully.

The HTTP request to `http://localhost:8080` returned:

`HTTP/1.1 200 OK`

This confirmed that the Nginx web server was running and accessible through the mapped host port.

## Screenshots

### Docker Desktop
![Docker Desktop](../screenshots/docker/docker-containers.webp)

### Nginx Web Server
![Nginx Web Server](../screenshots/docker/docker-nginex.png)

### Terminal Verification
![Docker Terminal](../screenshots/docker/docker-terminal.png)
