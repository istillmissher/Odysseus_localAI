# Odysseus_localAI

Private Local AI Workspace

A self-hosted AI workspace built with Odysseus and Ollama, designed for local AI inference, research, studying and software development.

The project focuses on privacy, independent model management and native Linux deployment.

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# Table of Contents
* Overview
* Features
* Architecture
* Prerequisites
* Installation
* Python Environment
* Ollama Setup
* Model Installation
* Model Configuration
* Connecting Odysseus to Ollama
* Testing
* Model Management
* Security and Privacy
* Troubleshooting
* Future Development
* Credits
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Overview

This project documents the deployment of a private, locally hosted AI environment.

It combines a web-based AI workspace with a local inference engine, allowing different language models to be used for different tasks.

The system is intended to support:

* General-purpose question answering.
* Academic studies and learning.
* Research assistance.
* Programming and debugging.
* Technical explanations.
* Laboratory-related learning and documentation.
* Future integration of personal knowledge bases.

AI inference is performed locally, without requiring a commercial cloud AI subscription.

# Features
* Local inference: Run language models locally.
* Multiple assistants: Separate general-purpose and coding models.
* Model switching: Select models according to the task.
* Native Linux deployment: Run the applications directly on Linux.
* Privacy-conscious design: Keep personal documents and local inference on the host machine.
* Independent model management: Download, register, test and manage models through Ollama.
* Extensibility: Designed for future integration of RAG, document retrieval and fine-tuning experiments.

# Architecture

The deployment consists of three primary components.


                  LOCAL LINUX HOST
                         |
                         |
                  ODYSSEUS WORKSPACE
                         |
                         |
                  LOCAL AI PROVIDER
                         |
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

Component responsibilities
Component	Responsibility
Odysseus	Main AI workspace and user interface
Ollama	Local inference and model management
General model	General questions, explanations and research assistance
Coding model	Programming, code generation and debugging
Prerequisites

The following software is required:

Linux operating system.
Python 3.
Git.
Ollama.
Odysseus.
A compatible web browser.
Sufficient RAM and storage for local inference.

Check the installed dependencies:

bash
python3 --version
git --version


Check system memory:

bash
free -h


Check available storage:

bash
df -h

Installation
1. Create a project directory
bash
mkdir -p ~/AI
cd ~/AI

2. Download Odysseus

Clone the repository:

bash
git clone https://github.com/odysseus-dev/odysseus.git


Enter the project directory:

bash
cd odysseus


Check the repository:

bash
git status

Use the repository's current installation instructions and verify the correct branch before proceeding.
Python Environment

Create a virtual environment:

bash
python3 -m venv venv


Activate it:

bash
source venv/bin/activate


Upgrade pip:

bash
python -m pip install --upgrade pip


Install dependencies according to the project's supplied instructions.

If a requirements file is provided:

bash
pip install -r requirements.txt


The virtual environment is used for Python application dependencies. Ollama is installed independently as a system application.

Ollama Setup

Install Ollama using its official Linux installation instructions:

https://ollama.com/download/linux

Verify installation:

bash
ollama --version


Enable and start the service:

bash
sudo systemctl enable --now ollama


Check service status:

bash
systemctl status ollama


Test the local API:

bash
curl http://127.0.0.1:11434/api/tags


A successful response should contain JSON describing the installed models.

Model Installation

Two locally hosted models are used.

Model role	Purpose
General-purpose assistant	Questions, studying, explanations and research
Coding assistant	Programming, debugging and code assistance

Actual model identifiers, repository references and quantization details are intentionally omitted from this public documentation.

Download models through Ollama:

bash
ollama pull <GENERAL_MODEL_REFERENCE>

bash
ollama pull <CODING_MODEL_REFERENCE>


Check installed models:

bash
ollama list

Model Configuration

Ollama supports custom model registrations through Modelfiles.

These allow existing models to be registered under convenient local names.

General-purpose assistant

Create a Modelfile:

bash
nano GeneralModelfile


Example:

text
FROM <GENERAL_MODEL_REFERENCE>

PARAMETER num_ctx 2048
PARAMETER temperature 0.6


Register it:

bash
ollama create general-assistant -f GeneralModelfile

Coding assistant

Create another Modelfile:

bash
nano CoderModelfile


Example:

text
FROM <CODING_MODEL_REFERENCE>

PARAMETER num_ctx 2048
PARAMETER temperature 0.2


Register it:

bash
ollama create coding-assistant -f CoderModelfile


Verify registration:

bash
ollama list


Note: These are example configurations. Actual context length and generation parameters should be adjusted according to available memory and model requirements.

Custom model names do not necessarily create additional copies of the underlying model weights.

Connecting Odysseus to Ollama

Start Odysseus using the startup instructions supplied by its repository.

Open the workspace through its configured local browser address.

Navigate to the model-provider settings.

Configure the local inference provider using the following example:

Setting	Configuration
Provider	Ollama / OpenAI-compatible
Base URL	http://127.0.0.1:11434/v1
API key	Blank if supported
General model	general-assistant
Coding model	coding-assistant

Save the provider configuration.

If model discovery or refresh is available, use it to retrieve the registered models.

Provider configuration options may differ between Odysseus versions. Refer to the installed version's documentation if the interface differs.
Testing
Test the general-purpose model
bash
ollama run general-assistant


Example prompt:

text
Explain how an internal combustion engine works.
Describe its major components and their functions.


Exit:

text
/bye

Test the coding model
bash
ollama run coding-assistant


Example prompt:

text
Write a Python program that calculates the
resistance of an electrical circuit using Ohm's law.

Explain the calculations and code.


Exit:

text
/bye

Verify the API

List available models:

bash
curl http://127.0.0.1:11434/v1/models


Test a non-streaming response:

bash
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


A successful response should contain a generated answer.

Model Management
View installed models
bash
ollama list

View currently loaded models
bash
ollama ps

Start the general assistant
bash
ollama run general-assistant

Start the coding assistant
bash
ollama run coding-assistant

Unload a model
bash
ollama stop general-assistant


Or:

bash
ollama stop coding-assistant


Models remain stored locally when unloaded.

Only models currently loaded for inference consume their active runtime memory.

Security and Privacy

Privacy is a central design objective.

Recommended precautions:

Keep local inference services restricted to trusted interfaces.
Do not expose unauthenticated model APIs to untrusted networks.
Use authentication for the AI workspace.
Protect local documents and databases.
Keep credentials outside the repository.
Maintain restrictive file permissions.
Keep the operating system and applications updated.
Review application permissions before enabling tools that execute code or access files.
Check service exposure
bash
sudo ss -ltnp


Verify that local AI services are not unintentionally exposed to external networks.

Check SELinux
bash
getenforce


An enforcing configuration is recommended.

Repository protection

A .gitignore file should exclude:

gitignore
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


Never publish personal documents, authentication credentials, private configuration files or sensitive application logs.

Troubleshooting
Ollama is not responding

Check the service:

bash
systemctl status ollama


Restart if necessary:

bash
sudo systemctl restart ollama


Test the API:

bash
curl http://127.0.0.1:11434/api/tags

Model not found

Check registered models:

bash
ollama list


Verify the exact model identifier and registration name.

Modelfile not found

Check the current directory:

bash
pwd
ls -la


Verify the Modelfile exists:

bash
ls -l CoderModelfile

Hugging Face authentication or manifest errors

When using model repositories:

Verify the repository reference.
Confirm that the requested model file exists.
Check whether repository access requires authentication.
Verify that the selected model format is supported.
Consider downloading the GGUF file directly and importing it locally.

Example local GGUF Modelfile:

text
FROM ./model-file.gguf

PARAMETER num_ctx 2048


Register:

bash
ollama create coding-assistant -f CoderModelfile

Model works in terminal but not in Odysseus

Check the local API:

bash
curl http://127.0.0.1:11434/v1/models


If direct API requests work but the workspace produces blank responses, investigate provider configuration, model identifiers and streaming compatibility.

Slow inference or high memory usage

Check memory:

bash
free -h


Check active models:

bash
ollama ps


Consider reducing context length or selecting a smaller quantization.

Future Development

Planned areas of development include:

Personal Knowledge Management
Retrieval-Augmented Generation (RAG).
Local document indexing.
Research paper retrieval.
Local embeddings.
Vector database integration.
AI Behaviour and Evaluation
Custom system instructions.
Specialised assistant profiles.
Evaluation datasets.
Response-quality testing.
Improved research workflows.
Machine Learning Experiments
Dataset preparation.
Small-scale fine-tuning.
LoRA experimentation.
Model comparison.
Integration of compatible fine-tuned models.

These are planned improvements, not currently implemented features.

Credits

This project builds upon existing open-source technologies.

Odysseus — AI workspace.
Ollama — Local model runtime.
Hugging Face — Model distribution and machine learning resources.

All third-party software and models remain subject to their respective licenses.

Project Status

Status: Initial local AI workspace configured.

Deployment: Native Linux installation.

Inference: Local execution.

Model management: Independent general-purpose and coding assistants.

Development direction: Private, extensible AI workspace with future knowledge retrieval and machine learning capabilities.

This documentation intentionally excludes personal identifiers, actual model identifiers, exact hardware specifications, private directory paths and machine-specific configuration details.
