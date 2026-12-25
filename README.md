# IBM Cloud Computing Internship

This repository contains practical assignments and hands-on implementations completed as part of the **AKTU–IBM Cloud Computing Virtual Internship**.

The repository focuses on learning and implementing IBM Cloud services, IBM Watson APIs, NoSQL databases, and Docker containerization through practical exercises.

---

## Technologies and Tools Used

- IBM Cloud
- IBM Watson Text-to-Speech
- IBM Watson Speech-to-Text
- IBM Cloudant (NoSQL Database)
- Docker
- Node.js
- Express.js
- REST APIs
- Postman
- JSON
- cURL
- npm
- Git and GitHub

---

## Project Structure

```text
Cloud-Computing/
│
├── 01-Text-to-Speech/
│   ├── README.md
│   ├── input.txt
│   ├── hello_world.ogg
│   └── tts-command.txt
│
├── 02-Speech-to-Text/
│   ├── README.md
│   ├── audio-file.flac
│   ├── stt-command.txt
│   ├── stt-response.json
│   └── transcript.txt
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
├── .env
├── .gitignore
└── README.md
```

---

## Practical 1: IBM Watson Text-to-Speech

**Objective:** Convert written text into spoken audio using IBM Watson Text-to-Speech.

**Implementation:**

1. Created an IBM Watson Text-to-Speech service instance.
2. Configured the service using its API URL and credentials.
3. Sent a POST request to the REST API using cURL.
4. Converted input text into an audio file.

**Files:**
- `input.txt` – Contains the input text.
- `tts-command.txt` – Contains the cURL command used for audio generation.
- `hello_world.ogg` – Generated audio output.
- `README.md` – Practical documentation.

**Result:** Successfully converted text into speech and generated an OGG audio file.

---

## Practical 2: IBM Watson Speech-to-Text

**Objective:** Convert audio into written text using IBM Watson Speech-to-Text.

**Implementation:**

1. Created an IBM Watson Speech-to-Text service instance.
2. Used an audio file as input.
3. Configured the API request using cURL.
4. Retrieved the transcription and confidence score from the API response.
5. Saved the recognized text in a separate file.

**Files:**
- `audio-file.flac` – Input audio file.
- `stt-command.txt` – Contains the cURL command used for transcription.
- `stt-response.json` – Stores the API response.
- `transcript.txt` – Contains the recognized text.
- `README.md` – Practical documentation.

**Result:** Successfully converted audio into text using IBM Watson Speech-to-Text.

---

## Practical 3: IBM Cloudant – NoSQL Database

**Objective:** Create and manage JSON documents using IBM Cloudant and retrieve stored documents using Postman.

**Services and Tools Used:**
- IBM Cloud
- IBM Cloudant
- Postman
- REST API
- JSON

**Implementation:**

1. Created an IBM Cloudant service instance through the IBM Cloud dashboard.
2. Created a database to store student feedback records.
3. Created three JSON documents containing student feedback information, including student name, department, email, subject, location, lecture response, and lab response.
4. Configured Postman to access the Cloudant REST API.
5. Used the HTTP GET method with the `_all_docs?include_docs=true` endpoint to retrieve all stored documents.

**Files:**
- `document-1.json` – First student feedback document.
- `document-2.json` – Second student feedback document.
- `document-3.json` – Third student feedback document.
- `postman-setup.md` – Postman setup and configuration.
- `README.md` – Practical documentation.

**Result:** Successfully retrieved all stored student feedback documents from IBM Cloudant using Postman.

---

## Practical 4: Docker Image Creation Using Node.js and Express

**Objective:** Create a Docker image for a Node.js application using a Dockerfile and run the application inside a Docker container.

**Technologies and Tools Used:**
- Docker
- Node.js
- Express.js
- JavaScript
- npm
- Docker Hub

**Implementation:**

1. Created a simple Node.js application using Express.js.
2. Installed the required npm dependencies.
3. Created a Dockerfile using the Node.js 20 base image.
4. Built a Docker image named `vinitimg` using the Docker build command.
5. Created and executed a Docker container using port mapping.
6. Tested the application through `http://localhost:7000`.
7. Learned Docker commands for listing, removing, tagging, pushing, and pulling images.

**Important Commands:**

Build Docker Image:

```bash
docker build -t vinitimg .
```

Run Docker Container:

```bash
docker run -p 7000:7000 vinitimg
```

List Docker Images:

```bash
docker images
```

List Running Containers:

```bash
docker ps
```

**Result:** Successfully created a Docker image and ran a Node.js Express application inside a Docker container.

---

## Learning Outcomes

Through these practical assignments, I am learning:

- Creating and managing services on IBM Cloud.
- Understanding and implementing Text-to-Speech and Speech-to-Text services.
- Integrating REST APIs using cURL.
- Working with NoSQL databases using IBM Cloudant.
- Creating, managing, and retrieving JSON documents.
- Configuring and testing APIs using Postman.
- Understanding Docker images and containers.
- Writing Dockerfiles and building Docker images.
- Running containerized Node.js applications.
- Managing Docker images and containers.
- Understanding image tagging and Docker Hub operations.
- Using Git and GitHub for version control and project management.

---

## Security and Credentials

- API keys, passwords, and service credentials are maintained in a local `.env` file.
- The `.env` file is excluded from Git tracking using `.gitignore`.
- The `.dockerignore` file excludes unnecessary files from Docker build context.
- No sensitive credentials or access tokens should be stored in this repository.

**Important:** Never upload API keys, passwords, or private credentials to GitHub or Docker Hub.

---

## Author

**Vinit Dadhich**

B.Tech CSE Student  
AKTU–IBM Cloud Computing Virtual Internship

---

## Repository

[GitHub – IBM Cloud Computing Internship](https://github.com/vinitdadhich18-tech/Cloud-Computing)