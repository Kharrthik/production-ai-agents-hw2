# Production AI Agents for Media Generation — Homework 2

Clean project setup for Homework 2 of the DataTalksClub **Production AI Agents for Media Generation** course.

## Project Structure

```text
production-ai-agents-hw2/
├── notebooks/
│   ├── 01_gpu_tools.ipynb
│   └── 02_judge_loop.ipynb
├── src/
│   ├── __init__.py
│   ├── gen.py
│   ├── gpu_utils.py
│   ├── job_gen.py
│   └── agent_utils.py
├── outputs/
│   ├── images/
│   ├── videos/
│   └── traces/
├── .env.example
├── .gitignore
├── pyproject.toml
├── uv.lock
└── README.md
```

## Setup

1. Sync dependencies with `uv`:
   ```bash
   uv sync
   ```
2. Copy `.env.example` to `.env` and fill in your Nebius API key, GPU endpoints, and S3 bucket configuration.
3. Copy the original course notebooks (`03-gpu-tools.ipynb`, `04-judge-loop.ipynb`) and `src/` modules from `DataTalksClub/production-ai-agents-for-media-generation` (`02-multi-agent-media-workflows`) into `notebooks/` and `src/`.
4. Launch Jupyter Notebook using the `hw2` kernel:
   ```bash
   uv run jupyter notebook
   ```
