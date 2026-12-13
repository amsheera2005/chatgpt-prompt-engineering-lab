# ChatGPT Prompt Engineering Lab

A beginner-friendly Python project for practising prompt-engineering techniques using ChatGPT or Gemini.

## Project Overview

This project explores how different prompt-engineering techniques influence AI-generated responses. It contains 15 prompt experiments that compare basic prompts with improved prompts and demonstrate how clear instructions, examples, context, and output constraints can improve response quality.

## Project Features

- 15 prompt experiments covering different prompt-engineering techniques.
- Basic and improved prompts for comparison.
- Before-and-after response documentation in `experiment_results.md`.
- A comparison checklist for analysing response differences.
- A cheat sheet containing 10 reusable prompt templates.
- Python utilities for rendering prompt templates, validating experiment records, and comparing response lengths.
- Unit tests using Python's built-in `unittest` framework.

## Project Structure

```text
prompt_engineering_lab/
│
├── experiments.json
├── experiment_results.md
├── cheat_sheet.md
├── prompt_utils.py
├── README.md
│
└── tests/
    └── test_prompt_utils.py
```

## Technologies Used

- Python
- JSON
- Markdown
- ChatGPT / Gemini
- Python unittest framework

## Requirements

- Python 3.8 or newer
- Access to ChatGPT or Gemini
- No paid API or external Python packages required

## Getting Started

1. Download or clone this repository.
2. Open the project folder in VS Code or a terminal.
3. Make sure Python is installed.
4. Run the unit tests using the command below.

```bash
python -m unittest discover -s tests -v
```

## Prompt Experiments

The project includes 15 experiments demonstrating the following techniques:

1. Zero-shot Prompting
2. Role Prompting
3. Few-shot Prompting
4. Structured Output (JSON)
5. Step-by-Step Prompting
6. Context-Based Prompting
7. Stepwise Task Instructions
8. Context Prompting
9. Persona Plus Constraints
10. Delimiter Use
11. Extraction with Missing Values
12. Idea Generation
13. Evaluation Rubric
14. Counterexample Request
15. Iterative Refinement

## How to Conduct the Experiments

1. Open `experiments.json`.
2. Copy a basic prompt and provide the required input to ChatGPT or Gemini.
3. Record the generated response.
4. Repeat using the improved prompt with the same input and model.
5. Compare both responses based on clarity, relevance, formatting, and completeness.
6. Record your observations in `experiment_results.md`.

For a fair comparison, use the same model and input for both prompts. Record the model and date used.

## Python Utilities

The project contains three utility functions in `prompt_utils.py`:

- `render_template()` – replaces placeholders in reusable prompt templates.
- `validate_experiment()` – checks whether an experiment record contains the required information.
- `compare_responses()` – compares response lengths and basic word counts.

### Example

```python
from prompt_utils import render_template

prompt = render_template(
    "Explain {topic} to a {audience}.",
    topic="APIs",
    audience="beginner"
)

print(prompt)
```

Output:

```text
Explain APIs to a beginner.
```

## Unit Testing

The project uses Python's built-in `unittest` framework to test the utility functions.

Run all tests with:

```bash
python -m unittest discover -s tests -v
```

The tests check:

- Prompt template rendering.
- Missing template values.
- Experiment record validation.
- Valid and invalid experiment records.
- Response word-count comparison.

## Project Scope

This project focuses on learning prompt-engineering techniques and basic Python testing. AI responses are generated manually using ChatGPT or Gemini. The Python utilities do not automatically connect to a language-model API.

## Learning Outcomes

Through this project, I explored how prompt structure, examples, context, roles, and output constraints affect AI-generated responses. I also practised Python functions, JSON data handling, documentation, and unit testing.

## Author

Created as a beginner-level AI project to practise prompt engineering and Python programming.