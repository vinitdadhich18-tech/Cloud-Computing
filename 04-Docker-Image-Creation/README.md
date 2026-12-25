# Docker Image Creation Using Node.js and Express

## Objective

To create a Docker image for a Node.js application using a Dockerfile, run the application inside a Docker container, and understand basic Docker image management commands.

## Technologies and Tools Used

- Docker
- Node.js
- Express.js
- JavaScript
- npm
- Docker Hub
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

The Dockerfile specifies the working directory, dependency installation, application files, exposed port, and application startup command.

### 4. Docker Image Creation

Built a Docker image named `vinitimg`:

```bash
docker build -t vinitimg .
```

### 5. Docker Container Creation

Created and ran a container:

```bash
docker run -p 7000:7000 vinitimg
```

The application can be accessed through:

```text
http://localhost:7000
```

Expected output:

```text
Hello docker
```

## Docker Commands Reference

### 1. Build Docker Image

```bash
docker build -t imagename .
```

Creates a Docker image using the Dockerfile in the current directory.

### 2. Create and Run Docker Container

```bash
docker run -p 7000:7000 imagename
```

Runs the image and maps the host port to the container port.

### 3. List Docker Images

```bash
docker images
```

Displays locally available Docker images.

### 4. Display Running Containers

```bash
docker ps
```

Displays currently running containers.

### 5. Display All Containers

```bash
docker ps -a
```

Displays all containers, including stopped containers.

### 6. Remove Docker Image

```bash
docker rmi imagename
```

Removes a Docker image if it is not being used by a container.

### 7. Forcefully Remove Docker Image

```bash
docker rmi -f imagename
```

Forcefully removes the specified image.

### 8. Tag Docker Image

```bash
docker tag imagename:latest dockerhubusername/imagename:latest
```

Creates a new tag for an existing image before uploading it to Docker Hub.

### 9. Push Docker Image to Docker Hub

```bash
docker push dockerhubusername/imagename:latest
```

Uploads the tagged image to Docker Hub.

### 10. Pull Docker Image

```bash
docker pull dockerhubusername/imagename:latest
```

Downloads the specified image from Docker Hub.

## Result

Successfully created a Docker image named `vinitimg` and ran a Node.js Express application inside a Docker container.

## Learning Outcomes

- Understanding Docker images and containers.
- Creating Dockerfiles.
- Building Docker images.
- Running Docker containers.
- Understanding port mapping.
- Listing and removing Docker images.
- Managing Docker containers.
- Tagging, pushing, and pulling Docker images using Docker Hub.

## Conclusion

Successfully containerized a Node.js application using Docker and learned basic Docker commands for image creation, container management, and Docker Hub operations.