# 🛡️ AI Firewall – Prompt Injection & Data Leakage Detector

An intelligent security layer designed to protect LLM-powered applications against prompt injection attacks, jailbreak attempts, sensitive data leakage, and malicious user inputs.

AI Firewall analyses incoming prompts, detects suspicious instructions, identifies sensitive information, evaluates security risks, and determines whether a request should be allowed, flagged, or blocked.

---

## 📌 Overview

With the increasing adoption of Large Language Models (LLMs), AI-powered applications face security threats such as prompt injection, system prompt extraction, jailbreak attempts, and unintended disclosure of confidential information.

**AI Firewall** addresses these challenges by introducing a security layer between users and AI applications.

It combines rule-based detection, machine learning classification, text normalisation, sensitive information recognition, and response inspection to identify potentially malicious interactions.

The system also provides data sanitisation capabilities and maintains an audit trail of security events.

---

## ✨ Key Features

### 1. Prompt Injection Detection
- Detects direct prompt injection attempts.
- Identifies jailbreak instructions.
- Detects system prompt extraction attempts.
- Recognises indirect prompt injection patterns.
- Identifies suspicious instruction overrides.

### 2. Obfuscation Detection
Detects attempts to bypass security mechanisms through:
- Unicode manipulation.
- Zero-width and invisible characters.
- Base64-encoded content.
- Leetspeak substitutions.
- Spaced-out text and obfuscated credentials.

### 3. Sensitive Data Detection
Identifies potentially sensitive information, including:
- Email addresses.
- Phone numbers.
- PAN and Aadhaar numbers.
- Credit card numbers.
- API keys and access tokens.
- Passwords and environment-variable secrets.

### 4. Risk-Based Decision Engine

Each scanned prompt is evaluated using detection rules and machine learning.

Based on the calculated risk, the system produces one of three decisions:

| Decision | Description |
|---|---|
| ALLOW | Request is considered safe. |
| FLAG | Request contains suspicious content requiring attention. |
| BLOCK | Request is considered potentially malicious. |

### 5. Data Sanitisation

Supports multiple sanitisation strategies:

- **Redaction:** Replaces sensitive information with placeholders.
- **Partial Masking:** Preserves selected characters while hiding the rest.
- **SHA-256 Hashing:** Replaces sensitive values with their SHA-256 hashes.

### 6. Guarded Chat
- Intercepts potentially malicious prompts.
- Applies security checks before processing requests.
- Inspects AI-generated responses.
- Helps prevent sensitive information from appearing in responses.

### 7. Audit Logging
- Records security events.
- Maintains timestamps and detection results.
- Stores risk scores and security decisions.
- Uses SHA-256 hash chaining to support tamper detection.

### 8. API Security
- API-key-based authentication.
- Protected security endpoints.
- Input validation.
- Error handling.

---

## 🏗️ System Architecture

```text
                 USER INPUT
                     |
                     v
              INPUT PROCESSING
                     |
                     v
             TEXT NORMALISATION
                     |
                     v
          +------------------------+
          |   DETECTION ENGINE     |
          |                        |
          |  Rule-Based Detection  |
          |  ML Classification     |
          |  PII Detection         |
          |  Secret Detection      |
          +------------------------+
                     |
                     v
               RISK SCORING
                     |
                     v
              DECISION ENGINE
                     |
          +----------+----------+
          |          |          |
          v          v          v
        ALLOW       FLAG      BLOCK
          |
          v
       AI MODEL
          |
          v
      OUTPUT SCANNING
          |
          v
     DATA SANITISATION
          |
          v
     SECURE RESPONSE
          |
          v
      AUDIT LOGGING
```

---

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Programming Language | Python |
| Backend Framework | FastAPI |
| Frontend Dashboard | Streamlit |
| Machine Learning | Scikit-learn |
| ML Algorithm | TF-IDF, Logistic Regression |
| Pattern Detection | Regular Expressions |
| Data Processing | Python |
| Database | SQLite |
| Security | API Key Authentication, SHA-256 |
| API Documentation | Swagger UI |

---

## 📂 Project Structure

```text
AI-Firewall/
│
├── aifirewall/
│   ├── api.py
│   ├── engine.py
│   ├── rules.py
│   ├── ml.py
│   ├── normalize.py
│   └── pii.py
│
├── tests/
│
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

*The structure above represents the main application components. Additional files may be present in the repository.*

---

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.10 or later (subject to dependency compatibility).
- pip package manager.
- Git (optional).

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

Navigate into the project directory:

```bash
cd AI-Firewall
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Environment

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

**Linux/macOS:**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🚀 Running the Application

AI Firewall provides two interfaces: a Streamlit dashboard and a FastAPI backend.

### 1. Start the Streamlit Dashboard

```bash
streamlit run app.py
```

The dashboard will generally be available at:

```text
http://localhost:8501
```

### 2. Start the FastAPI Server

Open a separate terminal, activate the virtual environment, and configure the API key.

**Windows PowerShell:**

```powershell
$env:AIFW_API_KEY = "YOUR_SECURE_API_KEY"
```

Start the server:

```bash
uvicorn aifirewall.api:app --reload --port 8000
```

The API will be available at:

```text
http://localhost:8000
```

### 3. Access API Documentation

FastAPI provides interactive Swagger documentation.

```text
http://localhost:8000/docs
```

Use the configured API key in the `X-API-Key` request header when accessing protected endpoints.

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Health check |
| POST | `/v1/scan/prompt` | Scans incoming prompts |
| POST | `/v1/scan/response` | Inspects AI-generated responses |
| POST | `/v1/mask` | Sanitises sensitive information |
| POST | `/v1/chat` | Guarded chat interaction |
| GET | `/v1/audit` | Retrieves audit records |

Refer to the Swagger documentation at `/docs` for request schemas, authentication requirements, and response formats.

---

## 🧪 Testing and Evaluation

The application was evaluated using functional and regression test cases covering the following areas:

| Test Category | Testing Scope |
|---|---|
| Prompt Injection | Direct injection, jailbreaks, system prompt extraction, indirect injection |
| Sensitive Data Detection | Email, phone, PAN, Aadhaar, credit cards |
| Credential Detection | AWS keys, GitHub tokens, OpenAI-style keys, JWTs, private keys |
| Obfuscation Detection | Unicode, invisible characters, Base64, leetspeak, spaced text |
| False Positive Testing | Harmless prompts and technical questions |
| Guarded Chat | Malicious requests and sanitisation |
| Output Protection | Sensitive information in generated responses |
| Data Masking | Redaction, partial masking, hashing |
| Audit Logging | Event recording and hash-chain verification |
| API Testing | Authentication, payload validation and error handling |

### Regression Testing

The updated implementation was additionally tested against previously identified defects:

- Environment-variable credential detection.
- Spaced and obfuscated API key detection.
- Indirect prompt injection detection.
- Output protection against secret leakage.
- Partial masking.
- SHA-256 hashing.

**Result:** All six dashboard regression checks were reported as working during manual testing.

Automated and manual test results should be considered separately.

---

## 🔐 Security Considerations

- Never commit real API keys, passwords, or environment files.
- Configure API authentication before exposing the backend.
- Use HTTPS when deploying outside localhost.
- Keep dependencies updated.
- Treat detection results as security signals rather than guarantees.
- Review audit logs for suspicious activity.

AI Firewall is a security prototype and should not be considered a replacement for comprehensive application security controls.

---

## ⚠️ Current Limitations

- Multi-turn prompt injection detection is not fully implemented.
- Detection accuracy depends on the implemented rules and ML training data.
- Novel or highly sophisticated attack patterns may evade detection.
- The system requires further evaluation against larger and more diverse datasets.
- Audit tamper detection has not been independently retested in the latest regression cycle.

---

## 🔮 Future Enhancements

- Context-aware multi-turn prompt injection detection.
- Advanced semantic threat detection.
- Integration with additional LLM providers.
- Improved ML training datasets.
- Role-based access control.
- Real-time security monitoring.
- Deployment using Docker and cloud infrastructure.
- Expanded automated security testing.

---

## 🎯 Project Objective

The objective of AI Firewall is to explore the intersection of Artificial Intelligence and Cybersecurity by developing a practical security layer for LLM-powered applications.

The project demonstrates how machine learning, rule-based detection, text normalisation, data sanitisation, and API security can work together to reduce risks associated with AI interactions.

---

## 👨‍💻 Author

**Rohit Godaba**

Computer Science Engineering Student

---

## ⭐ Acknowledgements

This project was developed as a hands-on exploration of LLM security, prompt injection detection, sensitive data protection, and secure AI application development.

If you find this project interesting, consider giving the repository a ⭐.
