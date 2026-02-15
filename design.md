# Design Document: AI-Powered Multilingual Civic Intelligence & Welfare Stability System

## 1. System Overview
This documents the high-level design for the Civic Intelligence & Welfare Stability System. The platform is designed to be a "Civic Twin" engine that personalizes government scheme discovery and models long-term welfare stability.

## 2. Architecture

### 2.1. High-Level Architecture
The system follows a microservices-based architecture with four primary layers:

```mermaid
graph TD
    User((User)) -->|Voice/Text| Interface[1. Multilingual Civic Interface]
    Interface --> API_Gateway[API Gateway]
    
    subgraph "Core Engines"
        API_Gateway --> PolicyEngine[2. Policy Simplification Engine]
        API_Gateway --> TwinEngine[3. Civic Twin & Eligibility Engine]
        API_Gateway --> StabilityEngine[4. Welfare Stability Analyzer]
        API_Gateway --> SimEngine[5. Life Event Simulator]
    end
    
    subgraph "Data & AI Layer"
        PolicyEngine --> VectorDB[(Vector DB - Policies)]
        TwinEngine --> UserDB[(User Profile DB)]
        TwinEngine --> SchemeKG[(Scheme Knowledge Graph)]
        StabilityEngine --> AnalyticsDB[(Analytics DB)]
    end
```

### 2.2. Component Description

#### 1. Multilingual Conversational Interface (Frontend)
-   **Tech Stack**: Next.js (React), TailwindCSS, Web Speech API / Bhashini API integration.
-   **Features**:
    -   Voice-first input/output.
    -   Persona-based UI adaptation (e.g., simplified high-contrast mode for seniors).
    -   Offline-capable PWA (Progressive Web App).

#### 2. Intelligent Policy Simplification Engine (Backend Service)
-   **Tech Stack**: Python (FastAPI/LangChain), OCR (Tesseract/PaddleOCR), LLM (GPT-4o/Llama 3).
-   **Function**:
    -   **Ingestion**: Scrapes and parses PDF/HTML policy documents.
    -   **Simplification**: Uses LLMs to summarize complex clauses into 5th-grade reading level text.
    -   **Structuring**: Converts free-text eligibility rules into executable JSON logic.

#### 3. Dynamic Eligibility & Civic Twin Engine
-   **Tech Stack**: Python, NetworkX (Graph), JSON-Logic.
-   **Core Logic**:
    -   Maintains a "Civic Twin" JSON profile for each user.
    -   Evaluates eligibility against the **Scheme Knowledge Graph**.
    -   Ranking algo: Scheme relevance score = f(potential_benefit, eligibility_probability, urgency).

#### 4. Welfare Stability & Benefit Cliff Analyzer
-   **Tech Stack**: Python (Pandas/NumPy), Scikit-learn.
-   **Algorithm**:
    -   **Stability Score**: Weighted average of benefit duration, reliability, and diversity of sources.
    -   **Cliff Detection**: Simulates income + $\delta$ to find points where $\sum$ Benefits drops sharply.
    -   **Visualization**: Returns data points for "Income vs. Net Benefit" charts.

#### 5. Life Event Simulator
-   **Tech Stack**: Python Simulation Engine.
-   **Function**:
    -   Copies the user's current state.
    -   Applies the event modifers (e.g., `family_size += 1`, `income += 50000`).
    -   Re-runs the Eligibility Engine on the modified state.
    -   Returns a "Before vs. After" comparison.

## 3. Data Design

### 3.1. User Profile (Civic Twin)
```json
{
  "user_id": "uuid",
  "demographics": {
    "age": 45,
    "gender": "Male",
    "caste_category": "OBC",
    "disability_status": false
  },
  "location": {
    "state": "Maharashtra",
    "district": "Pune",
    "zone": "Rural"
  },
  "economic": {
    "annual_income": 120000,
    "landholding_acres": 2.5,
    "occupation": "Farmer"
  }
}
```

### 3.2. Scheme Data Model
```json
{
  "scheme_id": "PM-KISAN",
  "name": "Pradhan Mantri Kisan Samman Nidhi",
  "benefits": {
    "type": "Cash Transfer",
    "amount": 6000,
    "frequency": "Annual"
  },
  "eligibility_rules": {
    "logic": "AND",
    "conditions": [
      {"var": "occupation", "eq": "Farmer"},
      {"var": "landholding_acres", "lte": 5.0} // Small/Marginal check
    ]
  }
}
```

## 4. API Specification (Key Endpoints)

-   `POST /api/v1/user/profile`: Create/Update Civic Twin.
-   `POST /api/v1/engine/check-eligibility`: Run eligibility check for current profile.
-   `POST /api/v1/engine/simulate`: Run "What-If" simulation.
-   `GET /api/v1/schemes/search`: Natural language search for schemes.
-   `GET /api/v1/stability/score`: Get current stability analysis.

## 5. Security & Privacy
-   **Data Minimization**: Collect only fields required for eligibility (no names/addresses stored if looking for anonymous check).
-   **Encryption**: AES-256 for stored PII.
-   **Consent**: Compliance with DPDP Act (India).

## 6. Depolyment Strategy
-   **Containerization**: Docker for all services.
-   **Orchestration**: Kubernetes (K8s) for scaling.
-   **CDN**: Cloudflare for static asset delivery and low-latency access in remote areas.
