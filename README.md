# Docker Containerization Lab

A hands-on learning project focused on Docker and containerizing Node.js applications.

This repository documents practical exercises completed while following the [Advent Containers course](https://github.com/codeanding/adviento-containers). The Node.js application is a practice example based on the course material. The work in this repository focuses on its Docker configuration, image building, optimization, and publishing.

## What's in this repository?

- `index.js`: Example application built with Node.js and Express.
- `package.json` and `package-lock.json`: Project dependencies and dependency lockfile.
- `Dockerfile`: Multi-stage Docker image build configuration.
- `.dockerignore`: Files and directories excluded from the build context.
- `README.md`: Project documentation.

## Technologies and concepts

- Docker image building and containerization.
- Multi-stage builds to separate dependencies from the runtime environment.
- Distroless images to reduce unnecessary components.
- Non-root container execution.
- Docker image size optimization.
- Vulnerability scanning with Trivy.
- Publishing images to Docker Hub.

## Published Docker image

The image is publicly available on Docker Hub:

`alejandrotelecom/docker-containerization-lab:v1`

## How to run the application

You don't need to clone this repository or build the image. You can pull and run the published image directly.

**1. Pull the image**

```bash
docker pull alejandrotelecom/docker-containerization-lab:v1
```

**2. Run the container**

```bash
docker run --rm -d --name docker-lab -p 3000:3000 alejandrotelecom/docker-containerization-lab:v1
```

**3. Test the application**

Open the following URL in your browser:

http://localhost:3000

Or run:

```bash
curl http://localhost:3000
```

Expected response:

```text
Hola desde mi contenedor
```

**4. Stop the container**

```bash
docker stop docker-lab
```

## Build the image locally

To explore the Dockerfile and build the image yourself:

```bash
git clone https://github.com/alejandro-telecom/docker-containerization-lab.git
cd docker-containerization-lab
docker build -t docker-containerization-lab:v1 .
```

## Security

The image was scanned with Trivy using the CRITICAL severity threshold. The scan reported no critical vulnerabilities.

The container is also configured to run as a non-root user (UID 65532).

## Project goal

This lab is part of my hands-on Docker learning journey. Its goal is to understand how to containerize an existing application, build more efficient images, apply security best practices, and publish images ready to run.
