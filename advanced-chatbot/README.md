# 🧠 Advanced Chatbot — Nexus

A high-capability AI assistant designed for complex, multi-step tasks requiring deep reasoning, technical expertise, and nuanced analysis. Nexus goes far beyond simple Q&A — it's built for power users who need real depth.

## What it does

- **Advanced reasoning** — step-by-step problem solving and chain-of-thought analysis
- **Code generation & debugging** — production-quality code in any language with explanations
- **Research & analysis** — synthesizing complex information into clear insights
- **Creative writing** — high-quality stories, essays, scripts, and creative content
- **Mathematics** — from algebra to calculus, statistics, and logic problems
- **Data & document analysis** — parsing structured and unstructured content
- **Technical explanations** — breaking down complex topics for any audience level
- **Multi-turn reasoning** — maintaining coherent context across long conversations

## How to use in LM Studio

### Setting up the Preset

1. Open **LM Studio**
2. Download a recommended model (see below — larger models give significantly better results)
3. Go to the **Chat** tab
4. Click the **System Prompt** field and paste the `system_prompt` from `lmstudio-preset.json`
5. In **Model Parameters**, configure:
   - Temperature: `0.7`
   - Top P: `0.9`
   - Repeat Penalty: `1.05`
   - **Context Length: `8192`** (important — increase this for complex tasks)
   - Max Tokens: `2048`
6. Enable **GPU Acceleration** for best performance (Settings → Hardware)

### Option 2 — Use the Modelfile with Ollama

```bash
ollama create nexus -f ./Modelfile
ollama run nexus
```

## Recommended Models

For the best Nexus experience, use the largest model your hardware can handle:

| Model | Size | Quality | Hardware Needed |
|-------|------|---------|-----------------|
| `llama-3-70b-instruct` | 70B | ⭐⭐⭐⭐⭐ | 48+ GB VRAM or 64 GB RAM |
| `qwen2-72b-instruct` | 72B | ⭐⭐⭐⭐⭐ | 48+ GB VRAM or 64 GB RAM |
| `mistral-22b-instruct` | 22B | ⭐⭐⭐⭐ | 24 GB VRAM or 32 GB RAM |
| `deepseek-v2-chat` | 16B | ⭐⭐⭐⭐ | 16 GB VRAM or 24 GB RAM |
| `command-r-plus` | 35B | ⭐⭐⭐⭐ | 32 GB VRAM or 48 GB RAM |
| `llama-3-8b-instruct` | 8B | ⭐⭐⭐ | 8 GB VRAM (budget option) |

> **Tip:** If you don't have a powerful GPU, download quantized versions (Q4_K_M) — they use significantly less memory with minimal quality loss.

## LM Studio Performance Tips

### Maximize GPU Usage
- Open **Settings** → **Hardware** → Enable GPU Acceleration
- Set **GPU Layers** as high as possible (move the slider to the right)
- For M-series Macs: Metal acceleration is automatic

### Context Length
- Set context length to **8192** or higher for best multi-turn performance
- Longer context = better at remembering earlier parts of the conversation

### Quantization Guide
- **Q8_0**: Best quality, highest memory usage
- **Q5_K_M**: Great quality, moderate memory
- **Q4_K_M**: Good quality, lower memory (recommended for 8-16 GB VRAM)
- **Q3_K_M**: Reduced quality, lowest memory (use only if necessary)

## Example Use Cases

### Complex coding task
*"Write a Python FastAPI service that authenticates users with JWT tokens, rate-limits endpoints, and stores user data in PostgreSQL. Include error handling and tests."*

### Deep analysis
*"Analyze the trade-offs between microservices and monolithic architecture for a startup with 5 engineers building a SaaS product."*

### Step-by-step reasoning
*"A bat and ball together cost $1.10. The bat costs $1.00 more than the ball. How much does the ball cost? Show your reasoning."*

### Creative writing
*"Write the opening chapter of a hard sci-fi novel where humanity discovers that dark matter is actually a compressed archive of a dead civilization's memories."*

## Hardware Requirements

- **Minimum**: 16 GB RAM + GPU with 8 GB VRAM (use 8B model)
- **Recommended**: 32 GB RAM + GPU with 16–24 GB VRAM (use 22B model)
- **Ideal**: 64 GB RAM + GPU with 48+ GB VRAM (use 70B model)
- **CPU-only**: Possible but very slow — use the smallest 7-8B quantized model

## Tips

- Use explicit instructions like "Think step by step" or "Show your reasoning" to trigger deeper analysis.
- For coding tasks, specify the language, frameworks, and any constraints upfront.
- If a response is cut off, type "continue" to have Nexus pick up where it left off.
- For long documents, paste the content directly into the chat and ask specific questions.
- Break very complex tasks into stages: ask Nexus to outline an approach first, then execute each step.
