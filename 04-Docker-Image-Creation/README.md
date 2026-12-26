# Docker Image Creation Using Node.js and Express

## Objective

To create a Docker image for a Node.js application using a Dockerfile, run the application inside a Docker container, and understand Docker image management and publishing using Docker Hub.

## Technologies and Tools Used

- Docker Desktop
- Docker Hub
- Node.js 20
- Express.js
- JavaScript
- npm
- Git and GitHub

## Project Files

| File | Description |
|---|---|
| `app.js` | Contains the Express application. |
| `Dockerfile` | Contains instructions for building the Docker image. |
| `package.json` | Contains project dependencies. |
| `package-lock.json` | Records dependency versions. |
| `.dockerignore` | Excludes unnecessary files from the Docker build context. |

## Implementation

### 1. Application Creation

Created a simple Node.js application using Express.js.

The application listens on port `7000` and displays:

```text
Hello docker
```

### 2. Dependency Installation

Installed the required npm packages:

```bash
npm install express
npm install docker
```

### 3. Dockerfile Creation

Created a Dockerfile using the Node.js 20 base image.

The Dockerfile specifies:

- Base Node.js image.
- Working directory.
- Dependency installation.
- Application file copying.
- Exposed application port.
- Application startup command.

### 4. Docker Image Creation

Built a Docker image named `vinitimg`:

```bash
docker build -t vinitimg .
```

### 5. Docker Container Creation

Created and ran a container using the Docker image:

```bash
docker run -p 7000:7000 vinitimg
```

The application can be accessed through:

```text
http://localhost:7000
```

**Expected Output:**

```text
Hello docker
```

### 6. Docker Image Verification

Listed locally available Docker images:

```bash
docker images
```

Checked running containers:

```bash
docker ps
```

Listed all containers, including stopped containers:

```bash
docker ps -a
```

### 7. Docker Image Tagging

Tagged the locally created image with the Docker Hub repository name:

```bash
docker tag vinitimg:latest vinitdadhich/vinit_pbel_ibm:latest
```

This assigned a Docker Hub-compatible repository name to the existing local image.

### 8. Uploading Docker Image to Docker Hub

Uploaded the tagged image to Docker Hub:

```bash
docker push vinitdadhich/vinit_pbel_ibm:latest
```

The image was successfully published to the Docker Hub repository.

### 9. Pulling Docker Image from Docker Hub

Downloaded the published image:

```bash
docker pull vinitdadhich/vinit_pbel_ibm:latest
```

This command retrieves the image from Docker Hub to the local Docker environment.

## Docker Commands Reference

| Command | Purpose |
|---|---|
| `docker build -t imagename .` | Builds a Docker image. |
| `docker run -p 7000:7000 imagename` | Creates and runs a container with port mapping. |
| `docker images` | Lists local Docker images. |
| `docker ps` | Displays running containers. |
| `docker ps -a` | Displays all containers. |
| `docker rmi imagename` | Removes a Docker image. |
| `docker rmi -f imagename` | Forcefully removes a Docker image. |
| `docker tag imagename username/repository:tag` | Tags an image. |
| `docker push username/repository:tag` | Uploads an image to Docker Hub. |
| `docker pull username/repository:tag` | Downloads an image from Docker Hub. |
| `docker stop containername` | Stops a running container. |

## Docker Hub Repository

**Docker Hub Username:** `vinitdadhich`

**Repository Name:** `vinit_pbel_ibm`

**Image Tag:** `latest`

**Docker Hub Link:**

https://hub.docker.com/r/vinitdadhich/vinit_pbel_ibm

The repository is publicly accessible and contains the published Docker image.

## Result

Successfully created a Docker image named `vinitimg`, ran a Node.js Express application inside a Docker container, tagged the image with a Docker Hub repository name, uploaded it to Docker Hub, and practiced pulling the published image.

## Learning Outcomes

- Understanding Docker images and containers.
- Creating Dockerfiles.
- Building Docker images.
- Running Docker containers.
- Understanding port mapping.
- Listing and removing Docker images.
- Managing Docker containers.
- Tagging Docker images.
- Pushing images to Docker Hub.
- Pulling images from remote repositories.
- Understanding the process of containerizing Node.js applications.

## Conclusion

Successfully containerized a Node.js application using Docker and learned the basic commands for image creation, container management, and Docker Hub integration.

This practical provided hands-on experience with Docker image building, container execution, image tagging, uploading, and downloading.

## Security

- Do not upload API keys, passwords, or Docker credentials to GitHub.
- Keep sensitive environment variables outside source code.
- Use `.dockerignore` to exclude unnecessary files and sensitive information from the Docker build context.