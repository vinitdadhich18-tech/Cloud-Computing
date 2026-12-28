# Docker Image Creation Using Node.js, Express and IBM Cloud Container Registry

## Objective

To create a Docker image for a Node.js application using a Dockerfile, run the application inside a Docker container, publish the image to Docker Hub, and learn how to push container images to IBM Cloud Container Registry using IBM Cloud CLI.

## Technologies and Tools Used

- Docker Desktop
- Docker Hub
- IBM Cloud
- IBM Cloud CLI
- IBM Cloud Container Registry (ICR)
- IBM Cloud Code Engine CLI Plugin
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

### 8. Uploading Docker Image to Docker Hub

Uploaded the tagged image to Docker Hub:

```bash
docker push vinitdadhich/vinit_pbel_ibm:latest
```

The image was successfully published to Docker Hub.

### 9. Pulling Docker Image from Docker Hub

Downloaded the published image:

```bash
docker pull vinitdadhich/vinit_pbel_ibm:latest
```

This command retrieves the image from Docker Hub to the local Docker environment.

---

## IBM Cloud Container Registry Integration

### 10. IBM Cloud CLI Login

Installed IBM Cloud CLI for Windows 64-bit and restarted the system.

Logged in to IBM Cloud:

```bash
ibmcloud login
```

When the normal login attempt failed, authenticated using the passcode-based login command:

```bash
ibmcloud login -a https://cloud.ibm.com -u passcode -p YOUR_PASSCODE
```

Selected the `au-syd` region (Sydney).

**Note:** Replace `YOUR_PASSCODE` with the appropriate login passcode when executing the command. Never store actual credentials in this file or GitHub.

### 11. Installing IBM Cloud Code Engine Plugin

Installed the Code Engine plugin:

```bash
ibmcloud plugin install code-engine
```

Checked the installed plugin version:

```bash
ibmcloud ce version
```

Displayed the available Code Engine commands:

```bash
ibmcloud ce help
```

**Installed version:** `v1.64.3`

### 12. Checking Installed IBM Cloud Plugins

Listed the installed IBM Cloud CLI plugins:

```bash
ibmcloud plugin list
```

### 13. Installing Container Registry Plugin

Installed the IBM Cloud Container Registry plugin:

```bash
ibmcloud plugin install cr
```

**Installed version:** `1.4.2`

### 14. Docker Login to IBM Cloud Container Registry

Authenticated Docker with the IBM Cloud Container Registry:

```bash
ibmcloud cr login
```

The command successfully logged Docker in to the regional registry:

```text
au.icr.io
```

### 15. Checking Docker Images

Listed the locally available Docker images:

```bash
docker images
```

### 16. Building a New Docker Image

Built another Docker image from the existing application directory:

```bash
docker build -t cloudprac .
```

Verified the newly created image:

```bash
docker images
```

The image `cloudprac:latest` was successfully created.

### 17. Checking IBM Cloud Container Registry Namespaces

Listed the available namespaces:

```bash
ibmcloud cr namespaces
```

Initially, no namespace was available in the selected registry region.

### 18. Creating an IBM Cloud Container Registry Namespace

Created a new namespace named `vinitnamespace`:

```bash
ibmcloud cr namespace-add vinitnamespace
```

Verified the namespace:

```bash
ibmcloud cr namespaces
```

**Created Namespace:** `vinitnamespace`

**Resource Group:** `Default`

**Registry Region:** `au-syd`

### 19. Tagging the Docker Image for IBM Cloud

Tagged the locally built image with the IBM Cloud Container Registry address:

```bash
docker tag cloudprac au.icr.io/vinitnamespace/cloudprac:latest
```

This assigned the IBM Cloud registry address and namespace to the Docker image.

### 20. Pushing the Docker Image to IBM Cloud

Uploaded the tagged image to IBM Cloud Container Registry:

```bash
docker push au.icr.io/vinitnamespace/cloudprac:latest
```

The image layers were successfully uploaded.

**Final Image Reference:**

```text
au.icr.io/vinitnamespace/cloudprac:latest
```

The push operation returned a successful image digest, confirming that the image was published to IBM Cloud Container Registry.

---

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

## IBM Cloud CLI Commands Reference

| Command | Purpose |
|---|---|
| `ibmcloud login` | Logs in to IBM Cloud. |
| `ibmcloud plugin list` | Lists installed CLI plugins. |
| `ibmcloud plugin install code-engine` | Installs the Code Engine plugin. |
| `ibmcloud plugin install cr` | Installs the Container Registry plugin. |
| `ibmcloud ce version` | Displays the Code Engine plugin version. |
| `ibmcloud ce help` | Displays Code Engine commands. |
| `ibmcloud cr login` | Authenticates Docker with IBM Container Registry. |
| `ibmcloud cr namespaces` | Lists available registry namespaces. |
| `ibmcloud cr namespace-add NAME` | Creates a registry namespace. |

## Docker Hub Repository

**Docker Hub Username:** `vinitdadhich`

**Repository Name:** `vinit_pbel_ibm`

**Image Tag:** `latest`

**Docker Hub Link:**

https://hub.docker.com/r/vinitdadhich/vinit_pbel_ibm

The repository is publicly accessible and contains the published Docker image.

## IBM Cloud Container Registry Details

| Property | Value |
|---|---|
| Registry | IBM Cloud Container Registry |
| Region | `au-syd` |
| Registry Address | `au.icr.io` |
| Namespace | `vinitnamespace` |
| Image Name | `cloudprac` |
| Image Tag | `latest` |
| Full Image Reference | `au.icr.io/vinitnamespace/cloudprac:latest` |

## Result

Successfully created and ran a Dockerized Node.js Express application, published the image to Docker Hub, installed and configured IBM Cloud CLI plugins, created an IBM Cloud Container Registry namespace, and successfully pushed the Docker image to IBM Cloud Container Registry.

## Learning Outcomes

- Understanding Docker images and containers.
- Creating Dockerfiles.
- Building Docker images.
- Running Docker containers.
- Understanding port mapping.
- Managing Docker images and containers.
- Tagging and publishing images to Docker Hub.
- Understanding IBM Cloud CLI.
- Installing and managing IBM Cloud CLI plugins.
- Working with IBM Cloud Container Registry.
- Creating and managing registry namespaces.
- Authenticating Docker with IBM Cloud Container Registry.
- Pushing container images to a cloud registry.

## Conclusion

Successfully containerized a Node.js application using Docker and learned how to manage and publish Docker images using Docker Hub and IBM Cloud Container Registry.

This practical provided hands-on experience with Docker image creation, container execution, IBM Cloud CLI configuration, registry namespace management, image tagging, and cloud-based image publishing.

## Security

- Do not upload API keys, passwords, login passcodes, or access tokens to GitHub.
- Keep sensitive environment variables outside source code.
- Use `.dockerignore` to exclude unnecessary files and sensitive information from the Docker build context.
- Never include actual credentials in command examples or screenshots shared publicly.