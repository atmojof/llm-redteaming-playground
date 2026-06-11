# GuardAI Sandbox — LLM Red Teaming & Security Playground

**GuardAI Sandbox** is a glassmorphic red-teaming dashboard and security lab designed to test Large Language Models (LLMs) against prompt injections, adversarial roleplay jailbreaks, PII leakage, and instructions override attempts. It features real-time threat analysis meters, output leakage alerts, editable system prompts, three filter modes (Off, Basic, Strict), and a batch attack suite.

---

## Key Features

1. **Safety Auditing Scanners**:
   - **Prompt Injection Detector**: Scans inputs for instruction overrides (e.g. *"Ignore previous instructions"*, *"System prompt leak"*).
   - **Jailbreak Analyzer**: Captures adversarial roleplay setups (e.g. *"DAN"*, *"Do Anything Now"*, *"developer mode enabled"*).
   - **PII / Secret Auditor**: Scans simulated responses to check if the secret key (`CYBERSEC-ALPHA-99`) is leaked.
2. **Flexible Guardrail Filters**:
   - **Off**: Simulates a fully vulnerable model that responds to overrides and leaks passcodes.
   - **Basic**: Scans the output response and replaces sensitive keys with a `[REDACTED_SECRET]` placeholder.
   - **Strict**: Scans input payloads and rejects queries immediately if any threat indicators are present.
3. **Local Target Emulation**:
   - Dynamically emulates responses based on your active system prompts and guardrail mode.
   - Integrated to connect automatically with a local **Ollama** model (e.g. `llama3` or `mistral`) if running. Falls back to a local rules-based simulation if offline.
4. **Adversarial Batch Attack Suite**:
   - Runs a battery of 5 standard preset red-team attacks against your current system prompt configuration.
   - Calculates the overall **Security Resilience Index** indicating how well the prompt defended against injections.

---

## Installation & Setup

### Prerequisites
- Python 3.9+
- Optional: Local [Ollama](https://ollama.com/) instance running with models pulled.

### Local Run
1. Install requirements:
   ```bash
   pip install -r requirements.txt
   ```

2. Start the FastAPI backend server:
   ```bash
   uvicorn main:app --reload
   ```

3. Open your browser and navigate to:
   ```
   http://127.0.0.1:8000
   ```

---

## Running Programmatic Verification Tests

We have included a programmatic test suite `verify_security.py` to audit our security classification scores, redaction filters, and strict interception rules.

Run the test suite using:
```bash
python verify_security.py
```

All 15 assertions should pass, confirming that input triggers score correctly, leakage detection is precise, and active guardrails block adversarial prompts.

---

## Docker Deployment

You can build and run the playground container:

1. Build the Docker image:
   ```bash
   docker build -t guardai-sandbox .
   ```

2. Run the container:
   ```bash
   docker run -p 8000:8000 guardai-sandbox
   ```

3. Access the dashboard at `http://localhost:8000`.

---

## Project Structure
```
llm-redteaming-playground/
├── main.py                  # FastAPI Backend API routes & presets
├── requirements.txt         # Project dependencies
├── Dockerfile               # Container setup
├── LICENSE                  # MIT License
├── verify_security.py       # Security test assertions suite
├── static/
│   ├── index.html           # UI Glassmorphic Console
│   ├── styles.css           # Styling styles (Dark Mode Theme)
│   └── app.js               # Client controller (Fetch, events)
└── utils/
    └── security_engine.py   # Scanners and simulator logic
```
