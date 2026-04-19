# 💬 Chatbot — Cosmo

A friendly, conversational AI chatbot for everyday chat, questions, and assistance. Cosmo is warm, approachable, and great for casual conversations.

## What it does

- Casual conversation and keeping you company
- Answering general knowledge questions
- Helping with everyday tasks (writing, planning, brainstorming)
- Explaining concepts in simple, friendly terms
- Offering suggestions and ideas

## How to use in LM Studio

### Option 1 — Load the Preset (Recommended)

1. Open **LM Studio**
2. Download a recommended model (see below)
3. Go to **Chat** tab
4. Click the **System Prompt** field and paste the contents of `lmstudio-preset.json` → `system_prompt`
5. In **Model Parameters**, set:
   - Temperature: `0.8`
   - Top P: `0.9`
   - Repeat Penalty: `1.1`
   - Context Length: `4096`
6. Start chatting!

### Option 2 — Use the Modelfile with Ollama

If you have [Ollama](https://ollama.com) installed:

```bash
ollama create cosmo -f ./Modelfile
ollama run cosmo
```

## Recommended Models

| Model | Size | Notes |
|-------|------|-------|
| `mistral-7b-instruct` | 7B | Great balance of speed and quality |
| `llama-3-8b-instruct` | 8B | Excellent conversational ability |
| `phi-3-mini-instruct` | 3.8B | Fast, good for lower-end hardware |
| `gemma-2-9b-instruct` | 9B | Highly capable for its size |

## Hardware Requirements

- **Minimum**: 8 GB RAM, any CPU (will be slow)
- **Recommended**: 16 GB RAM + GPU with 6 GB VRAM
- **Ideal**: 16 GB RAM + GPU with 8+ GB VRAM

## Tips

- Keep conversations friendly and open-ended for the best experience.
- Cosmo remembers context within a single session — you can refer back to earlier messages.
- If responses feel too long, ask it to "be more concise."
- If responses feel too short, ask it to "go into more detail."
