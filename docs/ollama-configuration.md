# Ollama Configuration

This document describes the configuration and operation of Ollama as the local inference provider.

## 1. Overview

Ollama manages locally installed language models and provides an API for applications to communicate with them.

In this deployment, Ollama acts as the inference backend for the Odysseus workspace.

## 2. Verify Installation

Check the installed version:

```bash
ollama --version
```

Check service status:

```bash
systemctl status ollama
```

Check API availability:

```bash
curl http://127.0.0.1:11434/api/tags
```

## 3. Model Storage

Models are downloaded and managed through Ollama.

List installed models:

```bash
ollama list
```

The model storage location is intentionally omitted from this public documentation.

## 4. Model Registration

Ollama supports custom model registrations through Modelfiles.

Example general-purpose Modelfile:

```text
FROM <GENERAL_MODEL_REFERENCE>

PARAMETER num_ctx 2048
PARAMETER temperature 0.6
```

Register:

```bash
ollama create general-assistant -f GeneralModelfile
```

Example coding Modelfile:

```text
FROM <CODING_MODEL_REFERENCE>

PARAMETER num_ctx 2048
PARAMETER temperature 0.2
```

Register:

```bash
ollama create coding-assistant -f CoderModelfile
```

These are illustrative configurations. Parameters should be adjusted according to model requirements and available resources.

## 5. API Configuration

Ollama provides an API for local applications.

Default local API endpoint:

```text
http://127.0.0.1:11434
```

OpenAI-compatible endpoint:

```text
http://127.0.0.1:11434/v1
```

Check available models:

```bash
curl http://127.0.0.1:11434/v1/models
```

## 6. Odysseus Provider Configuration

Where supported by the installed Odysseus version, configure:

| Setting | Value |
|---|---|
| Provider | Ollama / OpenAI-compatible |
| Base URL | `http://127.0.0.1:11434/v1` |
| API key | Blank if supported |
| General model | `general-assistant` |
| Coding model | `coding-assistant` |

Save the configuration and test each model independently.

The exact interface and provider fields depend on the installed application version.

## 7. Runtime Management

List registered models:

```bash
ollama list
```

List loaded models:

```bash
ollama ps
```

Run a model:

```bash
ollama run general-assistant
```

Stop a model:

```bash
ollama stop general-assistant
```

Repeat with the coding assistant when necessary.

Stopping a model unloads it from active inference memory but does not delete its stored model files.

## 8. Service Management

Check service status:

```bash
systemctl status ollama
```

Restart:

```bash
sudo systemctl restart ollama
```

Inspect recent logs:

```bash
sudo journalctl -u ollama -n 100 --no-pager
```

## 9. Performance Considerations

Inference performance depends on:

- Model parameter count.
- Quantization.
- Context length.
- Available RAM.
- CPU and GPU capabilities.
- Number of simultaneously loaded models.

For systems with limited memory, avoid loading unnecessary models simultaneously.

Monitor memory:

```bash
free -h
```

Monitor loaded models:

```bash
ollama ps
```

## 10. Security

The local Ollama API does not provide built-in authentication.

Do not expose it directly to untrusted networks.

Keep local access restricted and review network configuration before changing service bindings.

For additional guidance, see [Security](security.md).
