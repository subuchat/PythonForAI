# Large Language Models (LLM)

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/)

Welcome to the LLM learning section of this repository. This section is designed as a practical journey from basic prompting to building reliable model-powered applications.

---

## Learning Journey

```mermaid
flowchart LR
    A[Prompting] --> B[Model Access]
    B --> C[Tool Calling]
    C --> D[Structured Output]
```

| Stage | What you will learn |
|:--|:--|
| 1. Prompting | Design clear instructions, provide context, and guide LLM responses for useful and repeatable outcomes |
| 2. Model Access | Connect to open-source models locally and use hosted providers such as OpenAI |
| 3. Tool Calling | Let a model choose and invoke external tools or functions |
| 4. Structured Output | Return validated, consistent data that applications can safely process |

---

## 1. Prompting and Usage

Prompting is the starting point for working with LLMs. Experiments in this section will demonstrate how instructions, examples, roles, context, and input format influence model behavior.

Typical examples include:

- Asking direct questions and generating explanations
- Using system, developer, and user instructions
- Adding context to make answers domain-specific
- Using few-shot examples
- Refining prompts to improve accuracy and consistency
- Comparing outputs across prompts and model settings

> The goal is to move from simple prompts to repeatable prompt patterns that produce predictable results.

---

## 2. Accessing and Running Models

The next stage explores more than one way to access and run language models.

### Open-source and local models

Open-source models can be downloaded and run locally using Python libraries such as Hugging Face Transformers. Local execution provides:

- Greater control over model configuration
- Privacy for local experiments
- Freedom to experiment without relying on a hosted API
- A practical understanding of model loading and inference

**Notebook:** [Local Hugging Face model connection](./BasicConnectionandCall/connection_caling_llm/LLMfromHUggingFace_localRunUsingTransformer.ipynb)

### Hosted models

Hosted APIs provide ready-to-use access to powerful models through a service provider. Examples include OpenAI and other API-based model providers.

This approach provides:

- Simple setup through an API
- Access to larger or managed models
- Less infrastructure and maintenance
- Scalable application development

---

## 3. Tool Calling

Tool calling allows an LLM to identify when an external operation is needed and request the appropriate function, API, database query, or application action.

The workflow is:

1. Define available tools and their input schemas.
2. Send the tools and the user request to the model.
3. Let the model decide which tool to call.
4. Execute the requested tool.
5. Return the result to the model for the final response.

This approach helps models interact with live data and perform actions beyond text generation.

---

## 4. Structured Output

Structured output makes model responses predictable and easier to use in software applications.

Instead of receiving only free-form text, the application can receive typed fields such as JSON objects or validated Pydantic models.

```python
from pydantic import BaseModel


class Answer(BaseModel):
    summary: str
    confidence: float
    sources: list[str]
```

**Notebook:** [Pydantic examples](./BasicConnectionandCall/ToolCallingAndStruturedUsecase/pydantic_examples.ipynb)

Pydantic helps with:

- Schema definition
- Response validation
- Type safety
- Parsing model output
- Creating reliable application workflows

---

## Repository Structure

```text
LLM/
|-- README.md
`-- BasicConnectionandCall/
    |-- ToolCallingAndStruturedUsecase/
    |   `-- pydantic_examples.ipynb
    `-- connection_caling_llm/
        `-- LLMfromHUggingFace_localRunUsingTransformer.ipynb
```

---

## Recommended Sequence

1. Learn basic prompt structure and response behavior.
2. Compare open-source local inference with hosted APIs.
3. Try Hugging Face model loading and generation.
4. Explore OpenAI or other provider connections.
5. Experiment with tool definitions and function calls.
6. Use Pydantic and structured schemas for predictable outputs.

---

## Setup

Create and activate a virtual environment before installing packages.

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

For a macOS or Linux environment:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```