# IBM Cloud Computing Internship

This repository contains the practical assignments and hands-on implementations completed as part of the **AKTU–IBM Cloud Computing Virtual Internship**.

The project demonstrates the use of IBM Cloud services, IBM Watson APIs, IBM Cloudant NoSQL Database, and cloud-based workflows through practical exercises and API integrations.

---

## Technologies Used

- IBM Cloud
- IBM Watson Text-to-Speech
- IBM Watson Speech-to-Text
- IBM Cloudant (NoSQL Database)
- REST APIs
- Postman
- JSON
- cURL
- Windows CMD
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
├── 04-Workflow-Station/
│
├── .env
├── .gitignore
└── README.md
```

---

## Practical 1: IBM Watson Text-to-Speech

**Objective:** Convert written text into spoken audio using IBM Watson Text-to-Speech.

**Implementation:**

- Created an IBM Watson Text-to-Speech service instance.
- Configured the service using its API URL and credentials.
- Sent a POST request to the REST API using cURL.
- Converted input text into an audio file.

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

- Created an IBM Watson Speech-to-Text service instance.
- Used the generated audio file as input.
- Configured the API request using cURL.
- Retrieved the transcription and confidence score from the API response.
- Saved the recognized text in a separate file.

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

## Practical 4: Workflow Station

**Objective:** Develop a workflow-based application using IBM Cloud services.

This section is reserved for the workflow station practical, including its implementation, configuration, and documentation.

---

## Learning Outcomes

Through these practical assignments, I am learning:

- Creating and managing services on IBM Cloud.
- Understanding and implementing Text-to-Speech and Speech-to-Text services.
- Integrating REST APIs using cURL.
- Working with NoSQL databases using IBM Cloudant.
- Creating, managing, and retrieving JSON documents.
- Configuring and testing API requests using Postman.
- Managing API credentials using environment variables.
- Understanding cloud-based workflow implementation.
- Using Git and GitHub for version control and project management.

---

## Security and Credentials

- API keys, passwords, and service credentials are maintained in a local `.env` file.
- The `.env` file is excluded from Git tracking using `.gitignore`.
- No sensitive credentials or access tokens are stored in this repository.

**Important:** Never upload API keys, passwords, or private credentials to GitHub.

---

## Author

**Vinit Dadhich**

B.Tech Student  
AKTU–IBM Cloud Computing Virtual Internship

---

## Repository

[GitHub – IBM Cloud Computing Internship](https://github.com/vinitdadhich18-tech/Cloud-Computing)

