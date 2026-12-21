# Model Management

This document describes how locally installed language models are registered, tested, selected and unloaded.

## 1. Model Roles

The workspace uses separate assistants for different tasks.

| Assistant | Intended purpose |
|---|---|
| General-purpose assistant | Research, studying, explanations and general questions |
| Coding assistant | Programming, debugging and code explanations |

Actual model identifiers are intentionally omitted.

## 2. List Installed Models

```bash
ollama list
```

This displays registered models available to Ollama.

## 3. Check Loaded Models

```bash
ollama ps
```

This displays models currently loaded into runtime memory.

A registered model does not necessarily have to be loaded.

## 4. Run the General Assistant

```bash
ollama run general-assistant
```

Example test:

```text
Explain the difference between RAM and storage.
Provide a technical explanation and practical examples.
```

Exit the interactive session:

```text
/bye
```

## 5. Run the Coding Assistant

```bash
ollama run coding-assistant
```

Example test:

```text
Write a Python function that converts Celsius to Fahrenheit.
Explain the formula and each line of code.
```

Exit:

```text
/bye
```

## 6. Switch Between Models

Models can be selected through the workspace or directly through the Ollama CLI.

Run the required assistant:

```bash
ollama run general-assistant
```

Or:

```bash
ollama run coding-assistant
```

Only load models required for the current task to avoid unnecessary memory consumption.

## 7. Unload Models

Stop the general assistant:

```bash
ollama stop general-assistant
```

Stop the coding assistant:

```bash
ollama stop coding-assistant
```

This unloads the model from active inference memory without deleting its stored weights.

## 8. Delete a Model

To remove a registered model:

```bash
ollama rm <MODEL_ALIAS>
```

Be careful when removing models, particularly when aliases or other configurations depend on them.

## 9. Model Configuration

Custom model aliases can be created with Modelfiles.

Example:

```text
FROM <MODEL_REFERENCE>

PARAMETER num_ctx 2048
```

Register:

```bash
ollama create <MODEL_ALIAS> -f <MODELFILE>
```

## 10. Performance Monitoring

Check memory:

```bash
free -h
```

Check loaded models:

```bash
ollama ps
```

Check system processes:

```bash
top
```

For resource-constrained systems, use appropriately sized quantized models and conservative context settings.

## 11. Model Evaluation

Model performance should be evaluated using representative tasks.

Suggested evaluation categories:

- Factual question answering.
- Technical explanations.
- Programming accuracy.
- Debugging.
- Mathematical reasoning.
- Following instructions.
- Response consistency.

A model should not be considered reliable based on a single successful response.

Review important outputs independently.
