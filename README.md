# Free-to-use AIs

A collection of free, ready-to-use AI configurations you can download and run locally through [LM Studio](https://lmstudio.ai) or [Ollama](https://ollama.com). No subscriptions, no API keys, no data sent to the cloud — everything runs on your own machine.

## Available AIs

| AI | Name | Purpose |
|----|------|---------|
| 💬 [Chatbot](./chatbot/) | **Cosmo** | Friendly conversational AI for everyday chat and questions |
| 🎨 [Image Generation Bot](./image-generation-bot/) | **Pixel** | Expert prompt engineer for AI image generation tools |
| 👁️ [Visual Examination Bot](./visual-examination-bot/) | **Iris** | Multimodal AI for analyzing and describing images |
| 🧠 [Advanced Chatbot](./advanced-chatbot/) | **Nexus** | High-capability AI for complex reasoning, coding, and analysis |

---

## Quick Start

### Using LM Studio (Recommended)

1. **Download [LM Studio](https://lmstudio.ai)** — free, runs on Windows, Mac, and Linux
2. **Browse the model library** inside LM Studio and download a model (see each AI's README for recommendations)
3. **Open the Chat tab**, load your downloaded model
4. **Copy the system prompt** from the AI's `lmstudio-preset.json` file into the System Prompt field
5. **Set the inference parameters** as listed in the preset file
6. **Start chatting!**

### Using Ollama

1. **Install [Ollama](https://ollama.com)**
2. Navigate to an AI's folder
3. Run:
   ```bash
   ollama create <name> -f ./Modelfile
   ollama run <name>
   ```

---

## AI Descriptions

### 💬 Chatbot — Cosmo
A warm, friendly conversational AI perfect for everyday chat, brainstorming, answering questions, and keeping you company. Great for anyone new to local AI.

→ [View Chatbot README](./chatbot/README.md)

---

### 🎨 Image Generation Bot — Pixel
Pixel doesn't generate images itself — it crafts highly optimized prompts for image generation tools like Stable Diffusion, DALL-E, and Midjourney. Describe what you want, get a perfect prompt back.

→ [View Image Generation Bot README](./image-generation-bot/README.md)

---

### 👁️ Visual Examination Bot — Iris
A multimodal vision AI that examines images in detail. Upload a photo, screenshot, chart, or document and Iris will describe, analyze, and answer questions about it. **Requires a vision-capable model.**

→ [View Visual Examination Bot README](./visual-examination-bot/README.md)

---

### 🧠 Advanced Chatbot — Nexus
A powerful, high-capability AI built for complex tasks — multi-step reasoning, code generation, research analysis, mathematics, and more. Best experienced with a larger model (13B+).

→ [View Advanced Chatbot README](./advanced-chatbot/README.md)

---

## Hardware Guide

| Setup | What you can run |
|-------|-----------------|
| 8 GB RAM, no GPU | Small models (3-7B), CPU only — slow but functional |
| 16 GB RAM + 8 GB VRAM GPU | 7-8B models with GPU acceleration — great experience |
| 32 GB RAM + 16-24 GB VRAM GPU | 13-22B models — excellent quality |
| 64 GB RAM + 48 GB VRAM GPU | 70B+ models — best possible quality |

> **Tip:** Always download **quantized** model versions (look for Q4_K_M or Q5_K_M in the filename) — they use much less memory with minimal quality loss.

## File Structure

Each AI folder contains:
- **`Modelfile`** — Ollama/LM Studio compatible configuration with system prompt and parameters
- **`lmstudio-preset.json`** — JSON preset with all settings for easy LM Studio setup
- **`README.md`** — Detailed instructions, model recommendations, and usage tips

## Contributing

Feel free to fork this repository, create your own AI configurations, and share them! If you make improvements to any of the existing AIs, pull requests are welcome.
