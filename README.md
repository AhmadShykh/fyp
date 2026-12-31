# Tech For You — AI-Powered Website Security Assessment

<p align="center">
  <strong>Automated website security scanning with AI-assisted vulnerability analysis and report generation.</strong>
</p>

---

## Overview

**Tech For You** is a web-based website security assessment platform developed as a Final Year Project. It allows users to submit a website URL and run automated security scans using established security tools. The platform collects the scan outputs, sends the findings to a Large Language Model (LLM) for analysis, and produces a downloadable PDF report that presents the results in a more accessible format.

The project brings together a React-based user interface, a Node.js/Express application backend, an isolated scanning service, and an AI-powered analysis workflow.

## Key Features

- **Website URL Assessment:** Submit a target website URL to initiate a security assessment.
- **Multiple Scanning Tools:** Coordinate scans using OWASP ZAP, Nmap, and Metasploit.
- **Docker-Based ZAP Execution:** Run OWASP ZAP scans in a Docker container and collect structured JSON output.
- **AI-Assisted Analysis:** Send collected scan findings to an LLM service to generate a human-readable summary.
- **PDF Report Generation:** Create and upload a PDF report containing the generated analysis.
- **Results Dashboard:** Present scan information, including vulnerability severity distribution and notable findings.
- **Scan History:** Provide API support for users to access previous scan records.
- **Authentication and Access Plans:** Include user authentication and subscription-plan handling that can determine the scanning options available.

## How It Works

1. **Submit a Target** — The user enters the website URL through the React frontend.
2. **Authenticate and Validate** — The application backend verifies the user and checks the request.
3. **Run Security Scans** — The backend sends scan requests to the scanning service. The service runs the selected tools and collects their outputs.
4. **Aggregate Results** — The backend combines the available outputs from OWASP ZAP, Nmap, and Metasploit.
5. **Generate AI Analysis** — The collected findings are sent to the configured LLM service, which returns a readable summary.
6. **Create the Report** — The application generates a PDF from the AI-generated analysis and uploads it.
7. **Review Findings** — The frontend displays the scan results and dashboard information, with a link to the generated report.

## System Architecture

The application is organized into separate components:

| Component | Responsibility | Main Technologies |
|---|---|---|
| Frontend | User interface, scan workflow, progress display, and results dashboard | React, React Router, Bootstrap, Chart.js |
| Application Backend | Authentication, scan orchestration, history, subscriptions, and report workflow | Node.js, Express, MongoDB, Mongoose |
| Scanning Service | Executes security tools and returns scan output | Node.js, Docker, OWASP ZAP, Nmap, Metasploit |
| AI Analysis Service | Converts collected scan output into a natural-language summary | LLM integration |
| Report Generation | Produces and uploads downloadable PDF reports | PDFKit, pdf-lib |

### Scan Orchestration

The application backend communicates with a separate scanning service through HTTP requests. The scanning service supports three scan tools:

- **OWASP ZAP:** Runs the ZAP baseline scan for the free plan and the full scan for the premium plan, returning structured JSON output where available.
- **Nmap:** Performs host and service discovery against the target.
- **Metasploit Framework:** Runs the configured auxiliary scanner modules according to the selected plan.

The backend then forwards the collected scan output to the configured LLM endpoint and uses the resulting summary in the PDF report workflow.

## Technology Stack

### Frontend
- React
- JavaScript
- React Router
- Bootstrap
- Axios
- Chart.js

### Backend and Database
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- Axios

### Security Scanning and Infrastructure
- OWASP ZAP
- Nmap
- Metasploit Framework
- Docker
- Linux

### AI and Reporting
- Large Language Model (LLM) Integration
- PDFKit
- pdf-lib

## Repository Structure

The repository contains separate application and scanning-service directories:

```text
.
├── fyp/             # React frontend
├── fypbackend/      # Main Express API and application backend
└── linuxbackend/    # Security scanning service
```

The AI summarization service is configured as an external endpoint and is called by the application backend.

## Getting Started

This repository contains multiple components that need to be configured and run separately. The instructions below provide the high-level setup flow; the required environment values depend on your local deployment.

### Prerequisites

- Node.js and npm
- MongoDB
- Docker
- OWASP ZAP Docker image
- Nmap
- Metasploit Framework
- Access to the LLM service used for scan analysis

### 1. Clone the Repository

```bash
git clone https://github.com/AhmadShykh/fyp.git
cd fyp
```

### 2. Install Frontend Dependencies

```bash
cd fyp
npm install
npm start
```

The React development server starts using the configuration in the frontend project.

### 3. Configure and Run the Application Backend

```bash
cd ../fypbackend
npm install
```

Configure the backend environment variables before starting the server. At minimum, the application needs its MongoDB connection, authentication configuration, scanning-service address, and LLM service address. Refer to the backend configuration and source code for the exact variable names and values.

Start the backend:

```bash
node server.js
```

### 4. Configure and Run the Scanning Service

```bash
cd ../linuxbackend
npm install
```

Run this service in the Linux environment where Docker and the required scanning tools are installed and configured. The application backend must be able to reach the scanning service at the configured host and port.

> **Important:** OWASP ZAP full scans and Metasploit modules can actively interact with a target system. Only scan websites and systems that you own or have explicit permission to test. Keep the scanning service private and do not expose an unauthenticated scanning endpoint to the public internet.

## Configuration Notes

- Keep credentials, API keys, database connection strings, and service addresses in environment variables.
- Do not commit `.env` files or secrets to source control.
- Ensure the frontend, application backend, scanning service, MongoDB instance, and LLM service can communicate with one another.
- Configure the scanning environment with the required tools and permissions before submitting scan requests.

## Project Scope and Limitations

This project is an academic security-assessment platform and is intended to assist with identifying potential website security issues. Automated scanner output and LLM-generated explanations should be treated as findings for further investigation—not as proof that a vulnerability is exploitable or that a website is secure.

Scan coverage and results depend on target accessibility, scanner configuration, the selected plan, and the capabilities of the underlying tools. AI-generated summaries may require manual verification against the original scanner output.

## Academic Project

Developed as a **Final Year Project** for the Bachelor of Science in Computer Science program at **FAST-NUCES, Lahore**.

**Developer:** [Ahmad Ali](https://github.com/AhmadShykh)

---

## Disclaimer

This software is provided for educational and authorized security-testing purposes. You are responsible for obtaining permission before scanning any website, server, or network. The developers are not responsible for misuse or damage resulting from unauthorized testing.
