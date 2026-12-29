# CompanionAI: multi-agent counselling demo with a QLoRA anxiety adapter

A learning project in two parts: a QLoRA fine-tune of Llama 3.1 8B Instruct on anxiety-related counselling dialogues, and a prompt-based multi-agent chat pipeline (safety gate, router, specialist, judge, safety gate) exposed through Flask, Streamlit and a terminal CLI.

> **Not a medical device.** This is a learning and research project. It is not a substitute for professional mental-health care, has had no clinical review, and must not be relied on in a crisis. If you are in danger, contact local emergency services or a crisis line.

## What it does

- **Fine-tuning track.** Trains one LoRA adapter ("anxiety specialist") on top of 4-bit quantised `meta-llama/Meta-Llama-3.1-8B-Instruct`, sized to fit an 8 GB laptop GPU, and compares it with the base model on held-out data.
- **Multi-agent demo.** Each user message passes through a Llama Guard check, an LLM router (`ANXIETY` / `CRISIS` / `GENERAL`), a response step, an LLM judge that scores the reply, and a second Llama Guard check on the reply.
- **Three front ends.** A Flask JSON API (`app.py`), two Streamlit apps, and a terminal chat loop. A React dashboard under `frontend/` calls the Flask API.

The two tracks are **not connected**: the demo agents call hosted Llama models through the Groq API and are specialised by system prompt. The fine-tuned adapter is only loaded by the offline evaluation script.

## Architecture

Runtime pipeline as implemented in `app.py` and the terminal CLI. `streamlit_demo.py` follows the same steps but uses one fallback prompt for every non-anxiety route; `streamlit_app.py` is a shorter variant without the post-safety gate.

```mermaid
flowchart TD
    UI1["React dashboard<br/>frontend/"] -->|"POST /api/chat"| API["Flask API<br/>app.py"]
    UI2["Streamlit<br/>streamlit_demo.py"] --> G1
    UI3["Terminal CLI<br/>run_unified_system.py"] --> G1
    API --> G1{"Pre-safety gate<br/>LLMClient.check_safety"}
    G1 -->|unsafe| X["Fixed crisis-resources<br/>or refusal message"]
    G1 -->|safe| R["RouterAgent<br/>ANXIETY / CRISIS / GENERAL"]
    R --> S1["AnxietySpecialistAgent<br/>CBT system prompt"]
    R --> S2["Crisis prompt<br/>inline function"]
    R --> S3["General-support prompt<br/>inline function"]
    S1 --> J["JudgeAgent<br/>five 0-10 scores, APPROVE / REVISE"]
    S2 --> J
    S3 --> J
    J --> G2{"Post-safety gate"}
    G2 -->|unsafe| Y["Fixed apology message"]
    G2 -->|safe| Z["Reply + routing, judge score,<br/>approved flag"]
    G1 -.-> L["LLMClient (demo/core/llm_client.py)<br/>Groq chat-completions API"]
    R -.-> L
    S1 -.-> L
    J -.-> L
    G2 -.-> L
```

Offline fine-tuning track:

```mermaid
flowchart LR
    D["ShenLab/MentalChat16K<br/>dataset_loader.py"] --> P["anxiety_sft_*.jsonl<br/>prepared outside this repo"]
    P --> T["anxiety.py<br/>QLoRA training"]
    T --> A["models/anxiety_specialist_v1<br/>LoRA adapter"]
    A --> V["validate_model.py<br/>perplexity + side-by-side"]
    V --> O["validation_results/"]
```

### How the pieces work

- **Router** (`demo/agents/router_agent.py`): one low-temperature LLM call that must answer with a single word. The reply is matched by substring; anything else falls back to `GENERAL`. The "confidence" values it returns are constants, not model outputs.
- **Specialists**: one agent class exists (`AnxietySpecialistAgent`). Crisis and general handling are single prompt functions. All three use the same hosted model.
- **Judge** (`demo/agents/judge_agent.py`): scores safety, empathy, clinical quality, actionability and appropriateness, then parses an `APPROVE` / `REVISE` line. Unparseable output defaults to `REVISE`.
- **Safety gate** (`LLMClient.check_safety`): sends the text inside a hand-written Llama Guard category prompt (S1-S13) to a hosted Llama Guard model. `unsafe` blocks the turn; output that is neither `safe` nor `unsafe` is also treated as unsafe. A blocked self-harm input (S11) returns a fixed message with helpline pointers; other categories return a fixed refusal.

## Fine-tuning setup

| Item | Value |
|---|---|
| Base model | `meta-llama/Meta-Llama-3.1-8B-Instruct` |
| Method | QLoRA: 4-bit NF4 quantisation (float16 compute) + LoRA via PEFT, Hugging Face `Trainer` |
| LoRA | rank 8, alpha 16, dropout 0.1, targets `q_proj` and `v_proj` |
| Dataset | `anxiety_sft_{train,val,test}.jsonl` derived from `ShenLab/MentalChat16K`; first 2,000 train and 400 validation rows used |
| Prompt format | Llama 3.1 chat headers (system / user / assistant), max 512 tokens |
| Batch | 1, gradient accumulation 32 (effective 32) |
| Optimiser | AdamW, LR 1e-4, linear schedule, 50 warm-up steps, weight decay 0.01 |
| Duration | 2 epochs, 126 optimiser steps |
| Memory measures | fp16, gradient checkpointing, KV cache off |
| Hardware | NVIDIA RTX 4060 Laptop GPU, 8 GB VRAM |
| Output | 13.6 MB adapter (`adapter_model.safetensors`) |

Logged training loss: 1.63 at step 50, 1.06 at step 100 (`models/anxiety_specialist_v1/trainer_state.json`).

## Results

`validate_model.py` loads the base model and the base model plus adapter in turn, both 4-bit, and computes loss on up to 200 rows of the held-out test file.

| Model | Loss | Perplexity |
|---|---|---|
| Base Llama 3.1 8B Instruct | 2.02 | 7.54 |
| Base + anxiety adapter | 1.05 | 2.85 |

Source: `validation_results/metrics.json`. A separate run stored in `eval_outputs/metrics.json` (its script is not in the repository) gives 7.63 and 2.82.

How to read these numbers:

- Perplexity measures fit to the dataset's style. It is not evidence of better counselling.
- Loss is taken over the whole formatted conversation (system, user and assistant turns), and padded positions are not masked, in both training and evaluation.
- The eight side-by-side generations in `validation_results/comparisons.jsonl` and `eval_outputs/sxs.jsonl` were not scored. Some fine-tuned outputs are poor: one repeats the prompt in a loop and one is a few words long.
- The router, judge and safety gate have not been evaluated.

## Tech stack

- **Training and evaluation:** PyTorch, Transformers, PEFT, bitsandbytes, Datasets
- **Agents:** plain Python classes, `requests` calls to the Groq OpenAI-compatible endpoint
- **Serving:** Flask + flask-cors, Streamlit
- **Frontend:** React 19, Vite, Tailwind CSS, Framer Motion

## Getting started

### Chat demo

Requires Python 3.11 and a Groq API key.

```bash
pip install flask flask-cors requests python-dotenv streamlit
```

Create `.env` in the repository root (no example file is included):

```
GROQ_API_KEY=your_key
# optional overrides, defaults shown
LLAMA_INSTRUCT_MODEL=llama-3.1-8b-instant
LLAMA_GUARD_MODEL=llama-guard-3-8b
```

Then pick one:

```bash
streamlit run streamlit_demo.py       # chat UI with last-3-exchange context
python run_unified_system.py          # menu; option 2 is the terminal chat
python app.py                         # JSON API on http://localhost:3000
python -m demo.agents.test_agents     # one-message smoke run of router, specialist, judge
```

API endpoints: `GET /api/health`, `POST /api/chat` (`{"message": "...", "session_id": "..."}`), `GET /api/history/<session_id>`, `GET /api/stats`.

React frontend (Node 20): `cd frontend && npm install && npm run dev` serves on port 5000 and proxies `/api` to port 3000. After `npm run build`, `python app.py` also serves the built dashboard from `frontend/dist` on port 3000.

### Fine-tuning

Requires an NVIDIA GPU with 8 GB VRAM and Hugging Face access to the gated Llama 3.1 weights.

```bash
conda env create -f ai_env.yml   # export of the original Linux/WSL environment
python dataset_loader.py         # downloads MentalChat16K; edit the hard-coded output path first
python validate_setup.py         # hardware, package and model-cache checks
python anxiety.py                # trains the adapter
python validate_model.py         # perplexity + side-by-side comparison
```

The training JSONL files (`instruction`, `input`, `output` fields) are expected under `data_lake/mentalchat16k/processed/` and are not in the repository.

## Project structure

```
.
├── anxiety.py                  # QLoRA training script
├── validate_model.py           # base vs fine-tuned evaluation
├── validate_setup.py           # environment checks before training
├── dataset_loader.py           # dataset download
├── models/anxiety_specialist_v1/   # trained LoRA adapter, tokenizer files, training log
├── validation_results/, eval_outputs/   # metrics and side-by-side outputs
├── demo/
│   ├── core/llm_client.py      # Groq client and safety check
│   ├── core/orchestration.py   # standalone pipeline class (not used by the apps)
│   └── agents/                 # base, router, anxiety specialist, judge
├── app.py                      # Flask API
├── streamlit_demo.py           # Streamlit chat with conversation context
├── streamlit_app.py            # simpler Streamlit chat
├── run_unified_system.py       # launcher: web, terminal, or both
├── docs/notes/                 # uncurated setup and testing notes from development
└── frontend/                   # React + Vite dashboard
```

## Status and limitations

- **One adapter trained.** Only the anxiety adapter exists. Crisis and safety-classifier models appear in `validate_setup.py` as time estimates only.
- **The adapter is not served.** No app loads it; the demo uses hosted Groq models with prompts.
- **Data preparation is missing.** The script that turns MentalChat16K into the `anxiety_sft_*.jsonl` files is not in the repository, so the fine-tune cannot be reproduced from this repo alone. Training used a 2,000-row subset.
- **Judge does not gate in the apps.** `app.py`, the CLI and Streamlit return the reply even when the judge says `REVISE`; only the `approved` flag changes. There is no revision loop.
- **Safety gate is a single model call** with string parsing. It is untested, and the helpline details in the blocked-input message are hard-coded and unverified.
- **Stateless agents.** The Flask and CLI paths send only the current message to the model. `streamlit_demo.py` adds the last three exchanges as text.
- **Storage.** Chat history is kept in a process-level dictionary (or Replit DB when available). No authentication, no persistence, no privacy controls. Messages are sent to a third-party API.
- **Frontend checked in isolation only.** The React dashboard builds and renders (`npm run build`), but its chat round trip to the Flask API has not been re-tested, because the backend needs a Groq key to start.
- **Configuration drift.** Default Groq model IDs may need updating. The Streamlit sidebars show hard-coded model names.
- **Dependencies.** `requirements.txt` is a full freeze of the training machine and contains local build paths; install the packages listed above instead.
- **No automated tests or CI.** `demo/agents/test_agents.py` and the `test_*.py` files are manual scripts. `app.py` runs the Flask development server; debug mode is off unless `FLASK_DEBUG=1` is set.
- **No licence file.** The base model and the dataset are subject to their own licences.

## Origin and acknowledgements

- The fine-tuning scripts were written and run locally in September 2025. The agent pipeline and web layer were added in November 2025 for a hackathon demo (Vibeathon 2025), largely on Replit with the Replit AI agent. `replit.md` and the files under `docs/notes/` are AI-assistant session notes from that sprint, not curated documentation.
- `frontend/` started from the standard Vite React template.
- Dataset: [ShenLab/MentalChat16K](https://huggingface.co/datasets/ShenLab/MentalChat16K). Base model: Meta Llama 3.1 8B Instruct. Hosted inference: Groq.

---

Maaz Ahmed · [github.com/maazahmed17](https://github.com/maazahmed17)
