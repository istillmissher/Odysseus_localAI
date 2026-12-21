# Installation Guide

This document describes the general installation process for deploying the local AI workspace.

The deployment uses native Linux applications rather than requiring a container-based environment.

## 1. Prerequisites

Required components:

- Linux operating system.
- Python 3.
- Git.
- Ollama.
- Odysseus.
- Compatible web browser.
- Sufficient memory and storage.

Check the required tools:

```bash
python3 --version
git --version
```

Check available memory:

```bash
free -h
```

Check storage:

```bash
df -h
```

## 2. Create the Installation Directory

Create a dedicated directory:

```bash
mkdir -p ~/AI
cd ~/AI
```

## 3. Download Odysseus

Clone the repository:

```bash
git clone https://github.com/odysseus-dev/odysseus.git
```

Enter the project directory:

```bash
cd odysseus
```

Check repository status:

```bash
git status
```

Review the upstream repository instructions before installing dependencies.

## 4. Python Virtual Environment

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

Install application dependencies according to the repository instructions.

If a requirements file exists:

```bash
pip install -r requirements.txt
```

The Python virtual environment is separate from the system-wide Ollama installation.

## 5. Install Ollama

Follow the official Linux installation instructions:

https://ollama.com/download/linux

Verify installation:

```bash
ollama --version
```

Enable and start the service:

```bash
sudo systemctl enable --now ollama
```

Check its status:

```bash
systemctl status ollama
```

## 6. Verify the Ollama API

Test the local API:

```bash
curl http://127.0.0.1:11434/api/tags
```

A successful response should return JSON containing information about registered models.

## 7. Install Language Models

Download the required models through Ollama:

```bash
ollama pull <GENERAL_MODEL_REFERENCE>
```

```bash
ollama pull <CODING_MODEL_REFERENCE>
```

Verify the installed models:

```bash
ollama list
```

Actual model references are intentionally excluded from this public guide.

## 8. Start Odysseus

Follow the startup instructions provided by the installed Odysseus repository version.

Open the application using its configured local browser address.

Configure the local model provider using the instructions in:

[Ollama Configuration](ollama-configuration.md)

## 9. Verify the Deployment

Check the Ollama service:

```bash
systemctl status ollama
```

Check registered models:

```bash
ollama list
```

Check currently loaded models:

```bash
ollama ps
```

Test a model directly:

```bash
ollama run <MODEL_ALIAS>
```

## 10. Installation Notes

- Ollama is installed independently of the Python virtual environment.
- Models are stored locally by the inference runtime.
- Downloading a model and loading a model are separate operations.
- Actual performance depends on the model, quantization, context length and available resources.
- Odysseus configuration options may differ between releases.

For additional information, consult the official project documentation.
