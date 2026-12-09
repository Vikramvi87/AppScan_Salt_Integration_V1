# 🛡️ Salt Security & HCL AppScan (ASoC) Integration

An automated Node.js orchestration script that bridges **Salt Security** and **HCL AppScan on Cloud (ASoC)**.

This integration creates a closed-loop API security workflow by extracting real-time API discovery data from Salt Security and dynamically triggering an active **Dynamic Application Security Testing (DAST)** scan in HCL AppScan against the discovered API endpoints.

---

## 🚀 Features

- Automatically retrieves OpenAPI/Swagger specifications from Salt Security
- Uploads API definitions to HCL AppScan on Cloud (ASoC)
- Launches API DAST scans without manual intervention
- Creates a continuous API discovery-to-testing workflow
- Supports automated validation of newly discovered APIs

---

## 🏗️ Architecture & Data Flow

### Workflow

1. **Discovery** – Salt Security passively monitors traffic and discovers APIs.
2. **Extraction** – The Node.js script authenticates to Salt Security and downloads the latest OpenAPI definition.
3. **Staging** – The OpenAPI file is uploaded to HCL AppScan on Cloud.
4. **Execution** – AppScan imports the API definition and launches active DAST testing against the identified endpoints.

### Integration Flowchart

```mermaid
graph TD
    subgraph TargetEnv [Target Environment]
        Target[Target Application<br>demo.testfire.net]
    end

    subgraph SaltSec [Salt Security]
        Salt[Salt Security Platform<br>API Discovery & Inventory]
        OAS[(OpenAPI / Swagger<br>Dynamic File)]
        Salt -->|Monitors traffic & Generates| OAS
    end

    subgraph CICD [CI/CD or Local Environment]
        Node[Node.js Orchestrator Script]
    end

    subgraph ASoC [HCL AppScan on Cloud]
        ASoC_Auth[ASoC Auth API<br>/Account/ApiKeyLogin]
        ASoC_File[ASoC FileUpload API<br>/FileUpload]
        ASoC_Scan[ASoC Scan API<br>/Scans/Dast]
        Engine((AppScan DAST<br>Execution Engine))
    end

    Target -.->|API Traffic| Salt
    OAS -.->|1. GET OpenAPI Specification| Node

    Node -->|2. Authenticate| ASoC_Auth
    ASoC_Auth -.->|3. Returns Bearer Token| Node

    Node -->|4. Upload OpenAPI File| ASoC_File
    ASoC_File -.->|5. Returns File ID| Node

    Node -->|6. Trigger Scan| ASoC_Scan
    ASoC_Scan -->|7. Launch Scan| Engine

    Engine ==> |8. Active DAST Testing| Target

    classDef salt fill:#e3f2fd,stroke:#1e88e5,stroke-width:2px,color:#000
    classDef nodejs fill:#e8f5e9,stroke:#43a047,stroke-width:2px,color:#000
    classDef asoc fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px,color:#000
    classDef target fill:#ffebee,stroke:#e53935,stroke-width:2px,color:#000

    class Target target
    class Salt,OAS salt
    class Node nodejs
    class ASoC_Auth,ASoC_File,ASoC_Scan,Engine asoc
```

---

## 📋 Prerequisites

### Install Node.js

Ensure Node.js is installed on your Windows machine.

1. Download the latest LTS installer from:
   https://nodejs.org

2. Run the installer using default settings.

3. Verify the installation:

```bash
node -v
npm -v
```

---

## ⚙️ Installation

### Clone the Repository

```bash
git clone https://github.com/Vikramvi87/AppScan_Salt_Integrations.git
cd AppScan_Salt_Integrations
```

### Install Dependencies

Install the required packages:

```bash
npm install axios form-data
```

---

## 🔐 Configuration

Open **index.js** and update the configuration settings:

```javascript
// Salt Security Configuration
const SALT_API_URL =
  'https://api.secured-api.com/v1/unified-inventory/oas-swagger?hostname=YOUR_TARGET_DOMAIN';

const SALT_BEARER_TOKEN = 'YOUR_SALT_TOKEN';

// HCL AppScan on Cloud (ASoC) Configuration
const ASOC_KEY_ID = 'YOUR_ASOC_KEY_ID';
const ASOC_KEY_SECRET = 'YOUR_ASOC_KEY_SECRET';
const ASOC_APPLICATION_ID = 'YOUR_ASOC_APP_ID';
```

### Security Best Practices

⚠️ **Never commit credentials to GitHub.**

For production implementations:

- Use environment variables
- Store secrets in a secure vault
- Use a `.env` file excluded via `.gitignore`

Example:

```bash
SALT_BEARER_TOKEN=xxxxxxxxxxxx
ASOC_KEY_ID=xxxxxxxxxxxx
ASOC_KEY_SECRET=xxxxxxxxxxxx
ASOC_APPLICATION_ID=xxxxxxxxxxxx
```

---

## ▶️ Usage

Execute the script:

```bash
node index.js
```

---

## ✅ Expected Console Output

```text
Fetching OpenAPI file from Salt Security...

Successfully retrieved OpenAPI definition from Salt.

Saved OpenAPI file locally to salt_openapi.json for manual verification.

Authenticating with HCL AppScan on Cloud...

Uploading OpenAPI file to ASoC...

File uploaded successfully.
File ID: d89c3e73-2013-41fc-8e3d-a075299c72cf

Triggering AppScan DAST Scan...

ASoC API Scan successfully triggered!

Scan ID: 1234abcd-5678-efgh-9012-ijklmnop3456
```

---

## 📂 Project Structure

```text
AppScan_Salt_Integrations/
│
├── index.js
├── package.json
├── package-lock.json
├── README.md
└── salt_openapi.json
```

---

## 🛑 Troubleshooting

| Error | Primary Cause | Recommended Action |
|---------|--------------|-------------------|
| Cannot find module 'axios' | Missing Node.js packages | Run `npm install axios form-data` |
| 401 Unauthorized | Invalid or expired ASoC API credentials | Regenerate API keys and update configuration |
| 400 Bad Request | Invalid scan[ASoC Scan API<bre3f2fd,stroke:#1e88e5seUrl`, and `LoginKeys: []` are present |
| 500 Internal Error | Missing OpenAPI BaseUrl | Verify `ScanConfiguration.OpenAPI.BaseUrl` is populated |

---

## 🔒 Security Considerations

- Rotate ASoC API credentials regularly.
- Use least-privilege API access where possible.
- Protect Salt Security bearer tokens.
- Store secrets outside source control.
- Consider integrating with enterprise secret management solutions.

---

## 🎯 Use Cases

- Continuous API Security Validation
- API Discovery Driven DAST Testing
- CI/CD Security Automation
- Shadow API Identification and Testing
- DevSecOps Security Orchestration

---

## 👨‍💻 Author

**Vikram Vijan**

Senior Manager | Application Security & DevSecOps

GitHub: https://github.com/Vikramvi87
``
