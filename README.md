# MultiTurnClaudeAPI

A hands-on tutorial series for learning the Anthropic Claude API in Python, covering multi-turn conversations, system prompts, temperature control, output formatting, and streaming.

## Prerequisites

- Python 3.8+
- An [Anthropic API key](https://console.anthropic.com/)
- Jupyter Notebook or JupyterLab

## Setup

1. Clone the repository and install dependencies:
   ```bash
   pip install anthropic python-dotenv jupyter
   ```

2. Copy `.env` and add your API key:
   ```bash
   # .env
   ANTHROPIC_API_KEY="your-api-key-here"
   ```

3. Launch Jupyter and open any notebook:
   ```bash
   jupyter notebook
   ```

## Notebooks

Each topic includes a concept notebook and a hands-on exercise notebook.

| # | Notebook | What it covers |
|---|----------|---------------|
| 001 | `001_requests.ipynb` | Multi-turn conversations — managing message history across API calls |
| 001 | `001_chatexercise.ipynb` | Interactive chatbot loop with continuous conversation |
| 002 | `002_system_prompts.ipynb` | System prompts — shaping Claude's persona and behavior (math tutor example) |
| 002 | `002_system_promptsexercise.ipynb` | System prompt exercise — Python developer persona generating code |
| 003 | `003_temperature.ipynb` | Temperature parameter — controlling creativity and randomness |
| 004 | `004_Controlling_Output.ipynb` | Stop sequences and JSON parsing — generating structured outputs |
| 004 | `004_Controlling_OutputExercise.ipynb` | Output control exercise — generating formatted AWS CLI commands |
| 004 | `004_streaming.ipynb` | Streaming responses — real-time output using the stream API |

## Key Patterns

**Multi-turn conversation:**
```python
messages = []
messages.append({"role": "user", "content": "What is quantum computing?"})
response = client.messages.create(model="claude-sonnet-4-5", max_tokens=1000, messages=messages)
messages.append({"role": "assistant", "content": response.content[0].text})
# Add the next user turn and call again to continue the conversation
```

**System prompt:**
```python
client.messages.create(
    model="claude-sonnet-4-5",
    system="You are a math tutor. Guide students step-by-step rather than giving direct answers.",
    messages=messages,
    max_tokens=1000,
)
```

**Streaming:**
```python
with client.messages.stream(model="claude-sonnet-4-5", max_tokens=1000, messages=messages) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```

## Project Structure

```
MultiTurnClaudeAPI/
├── .env                          # API key (not committed)
├── .gitignore
├── LICENSE
├── README.md
├── 001_requests.ipynb
├── 001_chatexercise.ipynb
├── 002_system_prompts.ipynb
├── 002_system_promptsexercise.ipynb
├── 003_temperature.ipynb
├── 004_Controlling_Output.ipynb
├── 004_Controlling_OutputExercise.ipynb
└── 004_streaming.ipynb
```

## License

MIT — see [LICENSE](LICENSE).
