***

# NeMo Guardrails Chatbot Project

## Overview

This project demonstrates how to build a safe and responsible conversational AI system using **NVIDIA NeMo Guardrails** integrated with OpenAI GPT models. It enforces guardrails such as jailbreak detection, sensitive data masking, fact-checking, hallucination prevention, and content moderation to produce trustworthy and compliant chatbot interactions.

***

## Features

- **Input guardrails:** Detect and block jailbreak attempts and sensitive data exposure before passing user input to the model.
- **Output guardrails:** Fact-check model responses, identify hallucinations, and moderate unsafe content.
- **Custom conversational flows:** Flexible dialog definition using Colang (`.co`) files for user intents and bot responses.
- **Prompt engineering:** Structured prompts for effective fact checking and response validation.
- **Easy integration:** Lightweight Python API using `nemoguardrails` package.

***

## Project Structure

```
nemo-guardrails/
├── config/
│   ├── config.yml           # Guardrails configuration
│   ├── rails/
│   │   └── bot_flows.co     # Colang conversational flows
├── main.py                 # Python script to run the chatbot
├── test_guardrails.py      # Script to test guardrail behavior with prompts
├── requirements.txt        # Project dependencies
└── README.md               # This file
```


***

## Setup Instructions

1. **Clone the repository and navigate to the project folder**
```bash
git clone <your-repo-url>
cd nemo-guardrails
```

2. **Create and activate a Python virtual environment**
```bash
python3.11 -m venv venv
source venv/bin/activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Set your OpenAI API key**
```bash
export OPENAI_API_KEY="your_openai_api_key_here"
```

*For Windows PowerShell:*

```powershell
setx OPENAI_API_KEY "your_openai_api_key_here"
```

5. **Run the chatbot**
```bash
python main.py
```

6. **Run tests for guardrails (optional)**
```bash
python test_guardrails.py
```


***

## Configuration

### `config/config.yml`

- Defines the model (e.g., GPT-3.5-turbo).
- Specifies input and output guardrails (jailbreak detection, sensitive data masking, fact-check, moderation).
- Contains prompt templates guiding the fact-check and hallucination validation behavior.


### `config/rails/bot_flows.co`

- Defines user intents, bot responses, and conversational flows using Colang language.
- Enables flexible dialog logic and guardrails enforcement.

***