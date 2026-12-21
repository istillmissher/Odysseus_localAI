# Odysseus_localAI


# Private Local AI Workspace

A self-hosted AI workspace built with [Odysseus](https://github.com/odysseus-dev/odysseus) and [Ollama](https://ollama.com/), designed for local AI inference, research, studying and software development.

The project focuses on privacy, independent model management and native Linux deployment.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Ollama Setup](#ollama-setup)
- [Model Installation](#model-installation)
- [Model Configuration](#model-configuration)
- [Connecting Odysseus](#connecting-odysseus)
- [Testing](#testing)
- [Model Management](#model-management)
- [Security](#security)
- [Troubleshooting](#troubleshooting)
- [Future Development](#future-development)
- [Credits](#credits)

---

## Overview

This project documents a private, locally hosted AI environment.

It combines a web-based AI workspace with a local inference engine, allowing different language models to be used for different tasks.

### Main objectives

- General-purpose question answering.
- Academic studies and learning.
- Research assistance.
- Programming and debugging.
- Technical explanations.
- Laboratory-related learning.
- Future personal knowledge-base integration.

AI inference is performed locally without requiring a commercial cloud AI subscription.

## Features

- **Local inference:** Run language models locally.
- **Multiple assistants:** Separate general-purpose and coding models.
- **Model switching:** Select models according to the task.
- **Native Linux deployment:** Run applications directly on Linux.
- **Privacy-conscious design:** Keep personal documents and inference local.
- **Independent model management:** Manage models through Ollama.
- **Extensibility:** Future RAG and fine-tuning integration.

## Architecture

```text
                  LOCAL LINUX HOST
                         |
                  ODYSSEUS WORKSPACE
                         |
                  LOCAL AI PROVIDER
                         |
                       OLLAMA
                         |
                 -----------------
                 |               |
           GENERAL MODEL    CODING MODEL
                 |               |
                 -----------------
                         |
                  LOCAL INFERENCE
```

| Component | Responsibility |
|---|---|
| Odysseus | Main AI workspace |
| Ollama | Local inference and model management |
| General model | Questions, explanations and research |
| Coding model | Programming and debugging |

## Prerequisites

- Linux operating system.
- Python 3.
- Git.
- Ollama.
- Odysseus.
- Compatible web browser.
- Sufficient memory and storage.

Check dependencies:

```bash
python3 --version
git --version
```

Check memory:

```bash
free -h
```

Check available storage:

```bash
df -h
```

## Installation

### 1. Create a project directory

```bash
mkdir -p ~/AI
cd ~/AI
```

### 2. Download Odysseus

```bash
git clone https://github.com/odysseus-dev/odysseus.git
```

Enter the project directory:

```bash
cd odysseus
```

Verify the repository:

```bash
git status
```

Follow the repository's current installation instructions and verify the correct branch before proceeding.

## Python Environment

Create a virtual environment:

```bash
python3 -m venv venv
```

Activate it:

```bash
source venv/bin/activate
```

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

Install dependencies according to the project's supplied instructions.

If a requirements file is provided:

```bash
pip install -r requirements.txt
```

Ollama is installed independently of the Python virtual environment.

## Ollama Setup

Install Ollama using its official Linux instructions:

https://ollama.com/download/linux

Verify installation:

```bash
ollama --version
```

Enable and start the service:

```bash
sudo systemctl enable --now ollama
```

Check service status:

```bash
systemctl status ollama
```

Test the local API:

```bash
curl http://127.0.0.1:11434/api/tags
```

## Model Installation

Two locally hosted models are used.

| Model role | Purpose |
|---|---|
| General-purpose assistant | Questions, studying and research |
| Coding assistant | Programming and debugging |

Actual model identifiers and quantization details are intentionally omitted.

Download the models:

```bash
ollama pull <GENERAL_MODEL_REFERENCE>
```

```bash
ollama pull <CODING_MODEL_REFERENCE>
```

Verify:

```bash
ollama list
```

## Model Configuration

Ollama supports custom model registrations through Modelfiles.

### General-purpose assistant

Create:

```bash
nano GeneralModelfile
```

Example:

```text
FROM <GENERAL_MODEL_REFERENCE>

PARAMETER num_ctx 2048
PARAMETER temperature 0.6
```

Register:

```bash
ollama create general-assistant -f GeneralModelfile
```

### Coding assistant

Create:

```bash
nano CoderModelfile
```

Example:

```text
FROM <CODING_MODEL_REFERENCE>

PARAMETER num_ctx 2048
PARAMETER temperature 0.2
```

Register:

```bash
ollama create coding-assistant -f CoderModelfile
```

Verify:

```bash
ollama list
```

These are example configurations. Adjust context and generation parameters according to hardware and model requirements.

## Connecting Odysseus

Start Odysseus using the instructions provided by its repository.

Open the workspace in your browser.

Navigate to model-provider settings and configure:

| Setting | Value |
|---|---|
| Provider | Ollama / OpenAI-compatible |
| Base URL | `http://127.0.0.1:11434/v1` |
| API key | Blank if supported |
| General model | `general-assistant` |
| Coding model | `coding-assistant` |

Save the configuration.

Provider options depend on the installed Odysseus version.

## Testing

### General assistant

```bash
ollama run general-assistant
```

Example prompt:

> Explain how an internal combustion engine works.

### Coding assistant

```bash
ollama run coding-assistant
```

Example prompt:

> Write a Python program that calculates electrical resistance using Ohm's law.

### API verification

```bash
curl http://127.0.0.1:11434/v1/models
```

Test a non-streaming completion:

```bash
curl http://127.0.0.1:11434/v1/chat/completions \
-H "Content-Type: application/json" \
-d '{
  "model": "general-assistant",
  "messages": [
    {
      "role": "user",
      "content": "Explain the basic principles of electricity."
    }
  ],
  "stream": false
}'
```

## Model Management

View installed models:

```bash
ollama list
```

View loaded models:

```bash
ollama ps
```

Start the general assistant:

```bash
ollama run general-assistant
```

Start the coding assistant:

```bash
ollama run coding-assistant
```

Unload a model:

```bash
ollama stop general-assistant
```

Or:

```bash
ollama stop coding-assistant
```

Models remain stored locally when unloaded.

## Security

Recommended precautions:

- Restrict local AI services to trusted interfaces.
- Do not expose unauthenticated model APIs to untrusted networks.
- Protect workspace credentials.
- Keep private documents outside public repositories.
- Maintain restrictive file permissions.
- Keep applications updated.
- Review permissions for tools that execute code or access files.

Check listening services:

```bash
sudo ss -ltnp
```

Check SELinux:

```bash
getenforce
```

An enforcing configuration is recommended.

### Recommended .gitignore

```gitignore
.env
.env.*
!.env.example

venv/
.venv/
__pycache__/

*.log
*.db
*.sqlite
*.sqlite3

personal/
private/
documents/
knowledge/
backups/

*.pem
*.key
secrets/

.DS_Store
Thumbs.db
```

Never publish credentials, personal documents or sensitive application logs.

## Troubleshooting

### Ollama is not responding

```bash
systemctl status ollama
```

Restart:

```bash
sudo systemctl restart ollama
```

Test:

```bash
curl http://127.0.0.1:11434/api/tags
```

### Model not found

```bash
ollama list
```

Verify the registered model name.

### Modelfile not found

```bash
pwd
ls -la
```

Verify:

```bash
ls -l CoderModelfile
```

### Model works in terminal but not in Odysseus

Check:

```bash
curl http://127.0.0.1:11434/v1/models
```

If direct API requests work but the workspace displays blank responses, investigate provider configuration and streaming compatibility.

### Slow inference

```bash
free -h
```

```bash
ollama ps
```

Consider reducing context length or using a smaller quantization.

## Future Development

Planned improvements:

### Knowledge Management

- Retrieval-Augmented Generation (RAG).
- Local document indexing.
- Research paper retrieval.
- Local embeddings.
- Vector database integration.

### AI Behaviour

- Custom system instructions.
- Specialised assistant profiles.
- Evaluation datasets.
- Response-quality testing.

### Machine Learning

- Dataset preparation.
- Small-scale fine-tuning.
- LoRA experimentation.
- Model comparison.

These are planned features, not currently implemented capabilities.

## Credits

- [Odysseus](https://github.com/odysseus-dev/odysseus) — AI workspace.
- [Ollama](https://ollama.com/) — Local model runtime.
- [Hugging Face](https://huggingface.co/) — Model distribution and ML resources.

Third-party software and models remain subject to their respective licenses.

---

## Project Status

**Status:** Initial local AI workspace configured.

**Deployment:** Native Linux installation.

**Inference:** Local execution.

**Model management:** Independent general-purpose and coding assistants.

**Development direction:** Private, extensible AI workspace with future knowledge retrieval and machine learning capabilities.
