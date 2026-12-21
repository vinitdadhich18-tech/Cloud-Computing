# IBM Cloudant – NoSQL Database

## Objective
To create and manage JSON documents using IBM Cloudant and retrieve stored documents using Postman.

## Services and Tools Used
- IBM Cloud
- IBM Cloudant
- Postman
- REST API
- JSON

## Implementation

### 1. Cloudant Service Creation
Created an IBM Cloudant service instance through the IBM Cloud dashboard.

### 2. Database Creation
Created a database in IBM Cloudant to store student feedback records.

### 3. Document Creation
Created three JSON documents containing:
- Student name
- Department
- Email
- Subject
- Location
- Lecture response
- Lab response

### 4. Retrieving Documents Using Postman

**HTTP Method:** GET

**Endpoint:**
```text
https://YOUR_CLOUDANT_HOST/YOUR_DATABASE_NAME/_all_docs?include_docs=true
```

**Authorization:** Bearer Token

**Header:**
```text
Accept: application/json
```

### 5. Result
Successfully retrieved all stored JSON documents from IBM Cloudant using Postman.

## Learning Outcomes
- Understanding NoSQL databases.
- Creating databases and JSON documents.
- Managing document IDs.
- Using REST APIs.
- Retrieving database records using Postman.

## Conclusion
Successfully created an IBM Cloudant database, inserted multiple student feedback documents, and retrieved the records through Postman.

**Security:** No API keys, passwords, or access tokens are stored in this repository.