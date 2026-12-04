# Abyssal Mining Submarine

Software "brain" for a fully autonomous deep-sea mining drone (AUV).
The drone works alone: no cable, no control station. A team of AI agents on board plans, decides and acts.

## Docs
- [Plan](docs/PLAN.md): goals, architecture, phases
- [Research](docs/RESEARCH.md): what the industry and research papers do
- [Process](docs/PROCESS.md): how we work (spec-driven, 9 steps)

## Folders
- `docs/`: documents
- `specs/`: one folder per feature (spec, plan, checklist, tasks)
- `src/`: source code
- `data/`: data (not in git)
- `models/`: model files (not in git)
- `notebooks/`: experiments

## Local LLM storage (dev machine)
Models live outside the repo:
- Ollama: `E:\Models_LLM\ollama` (env var `OLLAMA_MODELS`)
- Hugging Face: `E:\Models_LLM\huggingface` (env var `HF_HOME`)
- GGUF files: `E:\Models_LLM\gguf`
