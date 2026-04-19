# 👁️ Visual Examination Bot — Iris

A multimodal AI that examines and analyzes images with exceptional attention to detail. Iris can describe, interpret, and answer questions about any visual content you provide.

## What it does

- Detailed description of image contents (objects, people, colors, textures)
- Scene interpretation and contextual analysis
- Text extraction and transcription from images
- Chart, graph, and diagram interpretation
- Anomaly and pattern detection
- Answering specific questions about image content
- Medical image descriptions (educational purposes only)
- Document and screenshot analysis

## ⚠️ Important: Requires a Vision-Capable Model

This bot **requires a multimodal (vision) model** — a standard text-only model will not work. In LM Studio, look for models tagged with **Vision** or **Multimodal**.

## How to use in LM Studio

1. Open **LM Studio**
2. Download a vision-capable model (see recommended models below)
3. Go to the **Chat** tab
4. Open the **System Prompt** field and paste the `system_prompt` from `lmstudio-preset.json`
5. Set parameters:
   - Temperature: `0.4`
   - Top P: `0.85`
   - Repeat Penalty: `1.1`
   - Context Length: `4096`
6. Upload an image using the image attachment button in the chat input
7. Ask Iris to analyze it or simply send the image for a full examination!

### Option 2 — Use the Modelfile with Ollama

```bash
ollama create iris -f ./Modelfile
ollama run iris
```

Then attach an image:
```
>>> Describe this image. /path/to/your/image.jpg
```

## Recommended Models

| Model | Size | Notes |
|-------|------|-------|
| `llava-v1.6-mistral-7b` | 7B | Best overall balance of quality and speed |
| `llava-llama-3-8b` | 8B | Strong reasoning + vision |
| `moondream2` | 1.8B | Tiny but capable, great for low-end hardware |
| `minicpm-v-2.6` | 8B | Excellent multilingual vision model |
| `bakllava-1` | 7B | Solid general-purpose vision model |

## Example Use Cases

### Describing a scene
Upload a photo and ask: *"What's in this image?"*

### Reading text in images
Upload a screenshot or photo of text and ask: *"What text is in this image? Please transcribe it."*

### Analyzing charts
Upload a graph and ask: *"What does this chart show? Summarize the key data points."*

### Identifying objects
Upload a photo and ask: *"List all the objects you can identify in this image."*

### Comparing images
Upload two images in sequence and ask: *"What are the differences between the first and second image?"*

## Hardware Requirements

- **Minimum**: 8 GB RAM + GPU with 6 GB VRAM (vision models are memory intensive)
- **Recommended**: 16 GB RAM + GPU with 8 GB VRAM
- **Ideal**: 32 GB RAM + GPU with 12+ GB VRAM for larger models

> **Note:** Vision models generally require more GPU memory than text-only models of the same parameter count. Use quantized versions (Q4_K_M or Q5_K_M) for a good balance of quality and memory usage.

## Tips

- Higher temperature values can lead to more imaginative interpretations — keep it low (0.3–0.5) for factual analysis.
- Ask specific questions to get more focused answers ("What color is the car?" rather than just sending the image).
- For OCR-style tasks (reading text), use a lower temperature (0.2–0.3) for accuracy.
- If the model misses something, you can follow up: *"Look more carefully at the top-left corner — what do you see?"*
