# IBM Cloud Computing Internship

A collection of practical assignments, experiments, and hands-on implementations completed as part of the **AKTU–IBM Cloud Computing Virtual Internship**.

This repository documents practical experience with IBM Cloud services, IBM Watson APIs, NoSQL databases, Docker containerization, Docker Hub, and Kubernetes using Minikube.

---

## About the Repository

The objective of this repository is to maintain and document the technical work completed during the internship.

The practicals focus on understanding cloud services, working with REST APIs, managing databases, creating containerized applications, and learning container orchestration.

---

## Technologies and Tools Used

| Technology | Purpose |
|---|---|
| IBM Cloud | Cloud service platform |
| IBM Watson Text-to-Speech | Text-to-audio conversion |
| IBM Watson Speech-to-Text | Audio-to-text conversion |
| IBM Cloudant | NoSQL database |
| REST APIs | Communication with cloud services |
| Postman | API testing |
| JSON | Data representation |
| cURL | API requests |
| Node.js | JavaScript runtime |
| Express.js | Web application framework |
| Docker | Application containerization |
| Docker Hub | Docker image repository |
| Kubernetes | Container orchestration |
| Minikube | Local Kubernetes environment |
| kubectl | Kubernetes command-line tool |
| Git and GitHub | Version control and project hosting |

---

## Repository Structure

```text
Cloud-Computing/
│
├── 01-Text-to-Speech/
│   └── README.md
│
├── 02-Speech-to-Text/
│   └── README.md
│
├── 03-Cloudant/
│   ├── README.md
│   ├── document-1.json
│   ├── document-2.json
│   ├── document-3.json
│   └── postman-setup.md
│
├── 04-Docker-Image-Creation/
│   ├── app.js
│   ├── Dockerfile
│   ├── package.json
│   ├── package-lock.json
│   ├── .dockerignore
│   └── README.md
│
├── 05-Minikube-Kubernetes/
│   ├── README.md
│   └── commands.txt
│
├── .env
├── .gitignore
└── README.md
```

---

# Practical 1: IBM Watson Text-to-Speech

## Objective

To convert written text into spoken audio using IBM Watson Text-to-Speech.

## Services and Tools Used

- IBM Cloud
- IBM Watson Text-to-Speech
- REST API
- cURL
- OGG audio format

## Implementation

1. Created an IBM Watson Text-to-Speech service instance.
2. Configured the service using its API endpoint and credentials.
3. Prepared the input text.
4. Sent a REST API request using cURL.
5. Generated an audio file from the provided text.

## Result

Successfully converted text into spoken audio using IBM Watson Text-to-Speech.

---

# Practical 2: IBM Watson Speech-to-Text

## Objective

To convert audio recordings into written text using IBM Watson Speech-to-Text.

## Services and Tools Used

- IBM Cloud
- IBM Watson Speech-to-Text
- REST API
- cURL
- Audio files
- JSON

## Implementation

1. Created an IBM Watson Speech-to-Text service instance.
2. Prepared an audio file as input.
3. Configured the API request using cURL.
4. Sent the audio file to the Watson Speech-to-Text service.
5. Retrieved the transcription and confidence score from the API response.
6. Saved the recognized text.

## Result

Successfully converted audio into text using IBM Watson Speech-to-Text.

---

# Practical 3: IBM Cloudant – NoSQL Database

## Objective

To create and manage JSON documents using IBM Cloudant and retrieve stored documents using Postman.

## Services and Tools Used

- IBM Cloud
- IBM Cloudant
- Postman
- REST API
- JSON

## Implementation

1. Created an IBM Cloudant service instance through the IBM Cloud dashboard.
2. Created a database to store student feedback records.
3. Created three JSON documents containing student feedback information.
4. Configured Postman to access the Cloudant REST API.
5. Used the HTTP GET method to retrieve stored database documents.

## API Endpoint

```text
https://YOUR_CLOUDANT_HOST/YOUR_DATABASE_NAME/_all_docs?include_docs=true
```

**HTTP Method:** GET

**Authorization:** Bearer Token

**Header:**

```text
Accept: application/json
```

## Result

Successfully created an IBM Cloudant database, stored multiple JSON documents, and retrieved the records through Postman.

---

# Practical 4: Docker Image Creation Using Node.js and Express

## Objective

To create a Docker image for a Node.js application, execute it inside a Docker container, and publish the image to Docker Hub.

## Technologies and Tools Used

- Docker Desktop
- Docker Hub
- Node.js
- Express.js
- JavaScript
- npm

## Implementation

1. Created a simple Node.js application using Express.js.
2. Installed the required npm dependencies.
3. Created a Dockerfile for the application.
4. Built a Docker image named `vinitimg`.
5. Created and executed a Docker container using port mapping.
6. Tagged the Docker image with a Docker Hub repository name.
7. Uploaded the image to Docker Hub.
8. Practiced pulling the published image from Docker Hub.

## Important Docker Commands

**Build Docker Image**

```bash
docker build -t vinitimg .
```

**Run Docker Container**

```bash
docker run -p 7000:7000 vinitimg
```

**List Docker Images**

```bash
docker images
```

**List Running Containers**

```bash
docker ps
```

**Tag Docker Image**

```bash
docker tag vinitimg:latest vinitdadhich/vinit_pbel_ibm:latest
```

**Push Docker Image**

```bash
docker push vinitdadhich/vinit_pbel_ibm:latest
```

**Pull Docker Image**

```bash
docker pull vinitdadhich/vinit_pbel_ibm:latest
```

## Docker Hub Repository

**Repository:** `vinitdadhich/vinit_pbel_ibm`

[View Docker Hub Repository](https://hub.docker.com/r/vinitdadhich/vinit_pbel_ibm)

## Result

Successfully created a Docker image, ran a containerized Node.js application, and published the image to Docker Hub.

---

# Practical 5: Minikube and Kubernetes Setup

## Objective

To install Minikube, configure Docker Desktop as its driver, and initialize a local Kubernetes cluster on Windows.

## Technologies and Tools Used

- Minikube
- Kubernetes
- kubectl
- Docker Desktop
- Windows PowerShell
- Windows Package Manager

## Implementation

1. Installed Minikube on Windows.
2. Configured the Minikube executable in the system PATH.
3. Verified the Minikube installation.
4. Started a local Kubernetes cluster using Docker Desktop as the driver.
5. Checked the cluster status using `minikube status`.
6. Verified the kubectl client installation and version.

## Important Commands

**Install Minikube**

```powershell
winget install Kubernetes.minikube
```

**Check Minikube Version**

```powershell
minikube version
```

**Start Kubernetes Cluster**

```powershell
minikube start
```

**Check Cluster Status**

```powershell
minikube status
```

**Check kubectl Version**

```powershell
kubectl version --client
```

## Installation Results

| Component | Version |
|---|---|
| Minikube | v1.39.0 |
| Kubernetes | v1.37.0 |
| kubectl Client | v1.36.1 |
| Driver | Docker Desktop |

## Result

Successfully installed Minikube, initialized a local Kubernetes cluster, and verified the kubectl client installation.

Further Kubernetes exercises and application deployment will be documented as they are completed.

---

## Overall Learning Outcomes

Through these practical assignments, I am developing hands-on knowledge of:

- Cloud computing fundamentals.
- IBM Cloud service management.
- IBM Watson AI services.
- Text-to-Speech and Speech-to-Text APIs.
- REST API integration using cURL.
- NoSQL database management using IBM Cloudant.
- JSON document creation and retrieval.
- API testing using Postman.
- Docker image creation and container management.
- Containerizing Node.js applications.
- Publishing and retrieving images using Docker Hub.
- Kubernetes fundamentals.
- Minikube installation and cluster initialization.
- kubectl command-line operations.
- Git and GitHub version control.

---

## Security and Credentials

- API keys and service credentials are maintained locally.
- The `.env` file is excluded from Git tracking using `.gitignore`.
- Sensitive credentials must never be committed to GitHub.
- Docker credentials should not be included in source files.
- Unnecessary files and secrets should be excluded from Docker build contexts using `.dockerignore`.

---

## Author

**Vinit Dadhich**

B.Tech Computer Science and Engineering  
AKTU–IBM Cloud Computing Virtual Internship

---

## Repository Links

- **GitHub:** https://github.com/vinitdadhich18-tech/Cloud-Computing
- **Docker Hub:** https://hub.docker.com/r/vinitdadhich/vinit_pbel_ibm

---

*This repository is maintained as a record of practical learning and implementation during the AKTU–IBM Cloud Computing Virtual Internship.*