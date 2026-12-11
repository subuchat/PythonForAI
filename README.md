# Python for AI

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)

This repository is a hands-on learning collection for progressing from Python fundamentals to machine learning, deep learning, natural language processing, and large language model (LLM) applications.

> Start with the fundamentals, build confidence with the scientific Python ecosystem, then move through the complete AI learning sequence.

---

## Learning Roadmap

```mermaid
flowchart LR
    A[Python Fundamentals] --> B[Python Libraries]
    B --> C[Machine Learning]
    C --> D[Deep Learning]
    D --> E[Large Language Models]
```

| Stage | Topic | What you will learn |
|:--|:--|:--|
| 1 | Python | Variables, operators, control structures, functions, and data structures |
| 2 | Python libraries | NumPy, Pandas, Matplotlib, and scientific computing basics |
| 3 | Machine learning | Regression, classification, preprocessing, training, and evaluation |
| 4 | Deep learning | Neural networks, CNNs, NLP techniques, and model workflows |
| 5 | LLMs | Prompting, open-source and hosted model access, tool calling, and structured output |

---

## Repository Sections

### 1. Fundamental of Python

Build the programming foundations needed for AI development.

Start with:

- [Variables and operators](./FundamentalOfPython/VariableAndOperators/)
- [Conditional statements](./FundamentalOfPython/Conditional/)
- [Data structures](./FundamentalOfPython/DataStrctures/)
- [Learning exercises](./FundamentalOfPython/YourLearningExcercises/)
- [OOP and configuration example](./FundamentalOfPython/probability_oop_app/)

Core topics include variables, formatted code, functions, `if`/`elif`/`else`, loops, strings, lists, sets, dictionaries, tuples, object-oriented programming, and environment configuration.

### 2. Python Libraries

Learn the supporting libraries used throughout the data and AI examples.

- [Matplotlib examples](./ExampleOfOtherlib/matplotlib_examples.py)
- NumPy for numerical arrays and calculations
- Pandas for data loading, cleaning, and tabular analysis
- Matplotlib for visualization

These tools form the base of later machine learning and deep learning workflows.

### 3. Machine Learning

Explore practical machine learning examples with scikit-learn.

The [machine learning section](./MachineLearningExamples/) covers:

- Supervised and unsupervised learning concepts
- Regression models and evaluation with metrics such as RMSE
- Classification models and accuracy-based evaluation
- Training and testing workflows
- Model comparison and practical exercises

Recommended notebook areas include:

- [Scikit-learn regression](./MachineLearningExamples/ScikitLearnRegressionExamples/)
- [Scikit-learn classification](./MachineLearningExamples/ScikitLearnClassificationExamples/)

### 4. Deep Learning

Continue with neural network and deep learning examples.

The [deep learning section](./MachineLearningExamples/DeepLearningExamples/) includes:

- Convolutional neural networks for image-focused tasks
- Natural language processing and text examples
- Regular expressions and named entity recognition
- Model experimentation and evaluation

A suggested order is:

1. Start with CNN examples.
2. Explore NLP notebooks.
3. Study additional deep learning concepts as they are added.

### 5. Large Language Models

Move from model training concepts to working with pretrained language models.

The [LLM section](./LLM/) is organized to demonstrate:

- Prompt design and LLM usage
- Open-source models run locally with Hugging Face
- Hosted model access through APIs such as OpenAI
- Tool calling and external function execution
- Structured output with Pydantic

It is recommended to follow the sequence described in the [LLM README](./LLM/README.md).

---

## Recommended Learning Sequence

1. Begin with [Python fundamentals](./FundamentalOfPython/).
2. Use [other library examples](./ExampleOfOtherlib/) for NumPy, Pandas, and Matplotlib.
3. Complete regression and classification examples in [Machine Learning](./MachineLearningExamples/).
4. Explore CNN and NLP experiments in [Deep Learning](./MachineLearningExamples/DeepLearningExamples/).
5. Study prompting and model connection patterns in [LLM](./LLM/).
6. Compare open-source local models with hosted API models.
7. Experiment with tool calling and structured output.

---

## Environment Setup

### Option 1: Python `venv`

**Windows:**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

**macOS or Linux:**

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### Option 2: `uv`

```powershell
python --version
uv --version
python -m pip install uv

uv venv --python 3.11
.venv\Scripts\Activate.ps1
uv pip install -r requirements.txt
```

For macOS or Linux, activate the environment with:

```bash
source .venv/bin/activate
```

### Install a single package

```bash
python -m pip install package_name
```

Keep project dependencies in `requirements.txt`, and update it as needed:

```bash
python -m pip freeze > requirements.txt
```

---

## Working with Jupyter

Install Jupyter dependencies if they are not already available, then start the notebook server:

```bash
python -m pip install jupyter
jupyter notebook
```

For hosted notebook use, Google Colab is suitable for the machine learning and deep learning notebooks. Using a local virtual environment is recommended for the Python, library, and LLM examples.
