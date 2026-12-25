# CodeForge

Give CodeForge a short project idea and it writes a first draft in `generated_project/`. I've included examples for a [calculator](pre_generated_project_calculator/) and a [to-do list](pre_generated_project_todo_app/).

The interesting part for me was splitting the work between three steps. One step plans the app, one turns that plan into file-level tasks, and the last reads and writes the files. You can follow the transitions in [graph.py](agent/graph.py).

## Setup

Use Python 3.11 and a [Groq API key](https://console.groq.com/keys).

```bash
git clone https://github.com/Nishant2102/CodeForge.git
cd CodeForge
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .sample_env .env
```

Set `GROQ_API_KEY` in `.env`, then run `python main.py`. A small prompt to try is “Build a calculator with a clear button and keyboard input.”

Prompts go to Groq. Keep private details out of them and check that your account has access to the model in `agent/graph.py`. Use a fresh working directory or back up earlier output before another run. Read the generated code and check its dependencies before running it.
