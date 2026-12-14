# 💊 PharmaShield AI
### AI & Blockchain Framework for Pharmaceutical Supply Chain Traceability and Counterfeit Detection

PharmaShield AI is an intelligent pharmaceutical supply chain verification system designed to improve medicine authenticity checks, traceability, and accountability from manufacturer to pharmacy.

The platform combines **AI-powered medicine package analysis, hash-based integrity verification, blockchain-based event tracking, role-based supply chain management, and IoT-based environmental monitoring** to identify suspicious medicines and maintain a transparent record of their movement.

---

## 🎯 Problem Statement

Counterfeit, substituted, and tampered medicines pose serious risks to patient safety. Traditional medicine verification relies heavily on printed package details and manual inspection, which cannot independently establish whether a medicine package has been altered or whether the batch has followed an authorised supply chain.

PharmaShield AI addresses this problem by introducing verification at multiple supply chain checkpoints, using the original manufacturer-verified information as the trusted reference.

---

## ✨ Key Features

### 1. 🤖 AI-Powered Medicine Verification

- Upload or capture medicine package images through the Transport App.
- Extract printed medicine information using AI-based image analysis.
- Extract medicine name, manufacturer, composition, batch number, manufacturing date, expiry date, dosage, and MRP.
- Perform image preprocessing to improve extraction quality.
- Detect visible packaging damage, including torn packaging, broken seals, crushed cartons, and damaged blister pockets.
- Compare extracted information against the trusted manufacturer baseline.
- Identify field-level mismatches and generate verification results.

**Verification statuses:**
- VERIFIED
- SUSPICIOUS
- EXPIRED
- FRAUD DETECTED
- REVIEW REQUIRED

### 2. 🔐 Blockchain & Hash-Based Traceability

- Generate SHA-256 hashes for verified medicine batch information.
- Maintain a trusted manufacturer baseline for each registered batch.
- Compare subsequent scans against the original baseline.
- Maintain tamper-evident records of important supply chain events.
- Record batch registration and custody transfer events.
- Maintain traceability of medicine batches across authorised participants.
- Support blockchain auditability and accountability.

### 3. 🚚 Role-Based Supply Chain Management

A single Transport Application supports multiple supply chain participants.

**Manufacturer**
- Register medicine batches.
- Upload medicine package images.
- Perform AI-based verification.
- Generate trusted baselines and hashes.
- View batch history.
- Transfer batches to authorised distributors.

**Distributor**
- View assigned batches and incoming deliveries.
- Receive and verify medicine batches.
- Transfer batches to authorised wholesalers.

**Wholesaler**
- Receive and verify batches.
- Maintain inventory.
- Transfer batches to authorised pharmacies.

**Pharmacy / Retailer**
- Receive and verify medicine batches.
- Maintain verified inventory.
- Identify suspicious medicines and report discrepancies.

### 4. 🏛️ Authority Web Portal

A centralized administrative portal for managing and monitoring the pharmaceutical supply chain.

- Organisation and participant management.
- Role-based user access.
- Authorised supply chain route configuration.
- Batch registration and monitoring.
- Current batch holder and journey visibility.
- Verification history and discrepancy monitoring.
- Fraud, route violation, and tampering alerts.
- Batch investigation and blocking.
- Blockchain audit history and regulatory reports.

### 5. 🌡️ IoT-Based Environmental Monitoring

Monitors medicine storage and transportation conditions using IoT hardware.

**Hardware Components:**
- ESP32 DevKit
- DHT11 Temperature and Humidity Sensor
- LDR Light Sensor

**Working:**
- ESP32 collects environmental sensor readings.
- Temperature, humidity, and light readings are transmitted to the backend.
- The backend checks readings against configured thresholds.
- Environmental threshold violations generate alerts.
- The system identifies the batch holding location associated with the alert.

### 6. ⚠️ Discrepancy Detection & Fraud Monitoring

- Identify medicine information mismatches.
- Detect hash integrity inconsistencies.
- Identify unauthorised supply chain transfers.
- Detect route violations and skipped intermediaries.
- Maintain discrepancy records with expected and actual values.
- Allow the Authority to investigate and block suspicious batches.

---

## 🏗️ System Architecture

PharmaShield AI consists of two primary applications connected through a common backend:

1. **Authority Web Portal:** Administrative management, supply chain monitoring, discrepancy investigation, and audit visibility.
2. **Transport Mobile/Web Application:** Role-based medicine registration, scanning, verification, and custody management.

Supporting services include the AI extraction service, blockchain ledger, and IoT monitoring component.

---

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Backend | Node.js, Express.js |
| Frontend | React.js, Vite, JavaScript, CSS3 |
| AI & Image Processing | Groq Vision (Qwen), Google Gemini, OpenAI SDK, Sharp |
| OCR | Tesseract.js |
| Blockchain Development | Solidity, Hardhat, Ethers.js |
| Hashing | SHA-256, Node.js Crypto |
| Data Storage | JSON-based persistence, MongoDB/Mongoose integration |
| IoT | ESP32, DHT11, LDR |
| Embedded Programming | C/C++, Arduino IDE |
| Communication | REST APIs, JSON, HTTP |
| Version Control | Git, GitHub |

---

## 📂 Repository Structure

```text
PharmaShield-AI/
│
├── authority-portal/
│   └── Authority Web Portal
│
├── backend/
│   └── Backend APIs and Business Logic
│
├── ocr-damage/
│   └── OCR and Package Damage Detection
│
├── pharmashield-blockchain/
│   └── Blockchain and Smart Contract Components
│
├── transport-app/
│   └── Role-Based Transport Application
│
├── uploads/
│   └── Uploaded Package Images
│
├── .env.example
├── .gitignore
├── start_all.bat
├── stop_all.bat
└── README.md
```

---

## 🔄 Medicine Verification Workflow

```text
Manufacturer Registers Medicine Batch
                  |
                  v
       Upload Medicine Image
                  |
                  v
       AI-Based Image Analysis
                  |
                  v
       Extract Printed Information
                  |
                  v
       Compare with Manufacturer Data
                  |
                  v
        Generate Trusted Baseline
                  |
                  v
         Generate SHA-256 Hash
                  |
                  v
        Record Batch Registration
                  |
                  v
       Transfer to Authorised Distributor
                  |
                  v
        Subsequent Participant Scans
                  |
                  v
       Compare Against Original Baseline
                  |
          +-------+-------+
          |               |
       MATCH           MISMATCH
          |               |
          v               v
      Verification    Discrepancy Record
          |               |
          v               v
     Next Transfer    Authority Review
```

---

## 🔒 Security & Access Control

- Role-based access control for supply chain participants.
- Authorised organisation-to-organisation transfer rules.
- SHA-256 hash-based data integrity checks.
- Tamper-evident blockchain event records.
- Centralised authentication and backend validation.
- Discrepancy tracking and batch blocking mechanisms.

---

## 🚀 Project Setup

The repository includes a Windows batch launcher for starting the development services.

### Prerequisites

- Node.js
- npm
- Python (for the local OCR and damage detection service)
- Required AI service credentials
- Git

### Running the Project

1. Clone the repository.
2. Install the dependencies for the respective modules.
3. Configure the required environment variables using `.env.example`.
4. Start the application using the provided launcher:

```bash
start_all.bat
```

To stop the running services:

```bash
stop_all.bat
```

The development environment starts the following services:

| Service | Local Port |
|---|---|
| Blockchain Ledger | 8545 |
| OCR & Damage Detection | 5001 |
| Backend API | 5000 |
| Authority Portal | 5173 |
| Transport Application | 5174 |

Refer to the individual module configurations for detailed setup instructions.

---

## 📌 Current Development Status

- Authority Web Portal and backend: Implemented.
- Organisation and user management: Implemented.
- Supply chain route configuration: Implemented.
- Manufacturer batch registration: Implemented.
- AI-based package extraction and verification: Implemented for manufacturer workflow.
- Trusted baseline and hash generation: Implemented.
- Blockchain batch registration and initial transfer: Implemented.
- Distributor, wholesaler, and pharmacy workflows: In progress.
- Extended discrepancy and blockchain audit workflows: In progress.
- IoT application integration and end-to-end testing: In progress.

---

## 🔮 Future Enhancements

- Complete verification across all supply chain participants.
- Expand blockchain event recording and audit functionality.
- Integrate IoT readings and alerts into application dashboards.
- Improve AI extraction accuracy using larger and more diverse datasets.
- Introduce QR-based medicine identification.
- Add GPS-based route verification.
- Improve scalability, security, and deployment readiness.

---

## 🌍 Social Impact

PharmaShield AI aligns with **SDG 3 – Good Health and Well-being** by addressing counterfeit and tampered medicines through improved verification and traceability.

The project also contributes to:
- **SDG 9:** Industry, Innovation and Infrastructure.
- **SDG 16:** Peace, Justice and Strong Institutions.

---

## 👥 Team

Developed as a Third Year Computer Engineering Semester V Mini Project at Don Bosco Institute of Technology, Mumbai.

---

**PharmaShield AI — Building a more transparent, traceable, and accountable pharmaceutical supply chain.**
