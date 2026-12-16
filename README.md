# IBM Cloud Computing Internship

## About the Project

This repository contains the practical work completed as part of the **AKTU–IBM Cloud Computing Internship**.

The project demonstrates the use of IBM Watson services, including Text-to-Speech and Speech-to-Text, through REST APIs and CMD commands using cURL.

## Technologies Used

- IBM Cloud
- IBM Watson Text-to-Speech
- IBM Watson Speech-to-Text
- REST APIs
- cURL
- Windows CMD
- Git and GitHub

## Project Structure

```text
Cloud-Computing/
│
├── 01-Text-to-Speech/
│   ├── hello_world.ogg
│   ├── input.txt
│   ├── README.md
│   └── tts-command.txt
│
├── 02-Speech-to-Text/
│   ├── audio-file.flac
│   ├── README.md
│   ├── stt-command.txt
│   ├── stt-response.json
│   └── transcript.txt
│
├── 03-Workflow-Station/
│
├── .env
├── .gitignore
└── README.md
```

## Practical 1: Text-to-Speech

**Objective:** Convert written text into spoken audio using IBM Watson Text-to-Speech.

**Files:**
- `input.txt` – Input text.
- `tts-command.txt` – cURL command used to call the IBM Text-to-Speech API.
- `hello_world.ogg` – Generated audio output.
- `README.md` – Practical documentation.

## Practical 2: Speech-to-Text

**Objective:** Convert an audio file into written text using IBM Watson Speech-to-Text.

**Files:**
- `audio-file.flac` – Input audio file.
- `stt-command.txt` – cURL command used to call the IBM Speech-to-Text API.
- `stt-response.json` – Complete API response.
- `transcript.txt` – Recognized text.
- `README.md` – Practical documentation.

**Recognition Confidence:** 94%

## API Credentials Management

IBM API credentials and service URLs are stored in a root `.env` file.

The `.env` file is excluded from Git tracking through `.gitignore` to prevent sensitive credentials from being uploaded to GitHub.

## Learning Outcomes

Through these practicals, I learned:

- How to create and use IBM Cloud services.
- How to work with Text-to-Speech and Speech-to-Text APIs.
- How to send API requests using cURL.
- How to manage API credentials using environment variables.
- How to process audio and text through cloud-based services.
- How to organize and maintain project files using Git and GitHub.

## Author

B.Tech Student

## Project Purpose

This repository documents the practical implementation and learning outcomes of the AKTU–IBM Cloud Computing Internship.