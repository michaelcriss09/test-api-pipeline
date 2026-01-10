# Jenkins API Testing Pipeline

[![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)](https://www.jenkins.io/)
[![Newman](https://img.shields.io/badge/Newman-FF6C37?style=flat-square&logo=postman&logoColor=white)](https://www.npmjs.com/package/newman)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org/)

Automated Jenkins pipeline for running API tests using Newman with detailed reporting.

![Pipeline Diagram](https://i.postimg.cc/DZQ7L36T/Captura-de-pantalla-2026-01-10-095028.png)


## Overview

This Jenkins pipeline automates API testing by executing Postman collections and generating reports in multiple formats (CLI, HTML, JUnit XML).

## Pipeline Flow

```mermaid
graph LR
    A[Fetch Code] --> B[Install Newman]
    B --> C[Run API Tests]
    C --> D[Generate Reports]
```

## Pipeline Stages

### Stage 1: Fetch Code
```groovy
checkout scm
```
Retrieves source code from the configured SCM repository.

### Stage 2: Install Newman
```groovy
npm install newman-reporter-htmlextra
npm install newman
```
Installs required dependencies:
- **newman**: Postman CLI runner
- **newman-reporter-htmlextra**: HTML report generator

### Stage 3: Run API Tests
```groovy
npx newman run collections/collection-requests.json \
  --reporters cli,junit,htmlextra \
  --reporter-htmlextra-export reports/newman.html \
  --reporter-junit-export reports/newman.xml
```
Executes the Postman collection and generates three types of reports:
- **CLI**: Console output
- **HTML**: Visual dashboard (`reports/newman.html`)
- **JUnit XML**: CI/CD integration (`reports/newman.xml`)

## Requirements

- Jenkins with Pipeline plugin
- Node.js and npm installed on Jenkins server
- Postman collection exported as JSON

## Setup

1. **Create Pipeline in Jenkins**:
   - New Item → Pipeline
   - Configure SCM repository
   - Point to Jenkinsfile

2. **Add Postman Collection**:
   - Export collection from Postman
   - Save as `collections/collection-requests.json`

3. **Run Pipeline**:
   - Build Now
   - Check Console Output for results
   - View reports in workspace

## Reports

| Format | Location | Purpose |
|--------|----------|---------|
| CLI | Console Output | Real-time execution feedback |
| HTML | `reports/newman.html` | Detailed visual report with metrics |
| JUnit | `reports/newman.xml` | CI/CD integration and trends |

## Local Execution

```bash
# Install dependencies
npm install newman newman-reporter-htmlextra

# Run tests
npx newman run collections/collection-requests.json \
  --reporters cli,junit,htmlextra \
  --reporter-htmlextra-export reports/newman.html \
  --reporter-junit-export reports/newman.xml
```

⚡ **Happy Testing, be free to explore!**
