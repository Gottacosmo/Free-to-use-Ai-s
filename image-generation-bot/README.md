# 🎨 Image Generation Bot — Pixel

An AI prompt engineer that transforms your ideas into detailed, optimized prompts for image generation tools. Pixel doesn't generate images directly — it crafts the perfect prompts to feed into Stable Diffusion, DALL-E, Midjourney, ComfyUI, and similar tools.

## What it does

- Turns vague ideas into rich, detailed image generation prompts
- Creates both positive prompts (what to include) and negative prompts (what to exclude)
- Suggests optimal settings (aspect ratio, CFG scale, sampling steps)
- Adapts prompts for different art styles (photorealistic, anime, fantasy, painterly, etc.)
- Helps refine and iterate on prompts for better results

## Example Usage

**You say:** "A cozy cabin in the snowy mountains at night"

**Pixel generates:**

> **Positive Prompt:**
> cozy wooden log cabin, snowy mountain landscape, night scene, warm glowing windows, snow-covered pine trees, starry sky with aurora borealis, smoke rising from chimney, deep snow on ground, photorealistic, cinematic lighting, 8k ultra detailed, sharp focus, masterpiece
>
> **Negative Prompt:**
> blurry, low quality, watermark, deformed, cartoon, oversaturated, flat lighting, extra objects
>
> **Recommended Settings:**
> - Aspect ratio: 16:9
> - Steps: 30
> - CFG Scale: 7.5
> - Style notes: Use a realistic checkpoint model like Realistic Vision or DreamShaper

## How to use in LM Studio

1. Open **LM Studio**
2. Download a recommended model (see below)
3. Go to **Chat** tab
4. Open the **System Prompt** field and paste the `system_prompt` from `lmstudio-preset.json`
5. Set parameters:
   - Temperature: `0.9`
   - Top P: `0.95`
   - Repeat Penalty: `1.05`
   - Context Length: `2048`
6. Describe the image you want and let Pixel craft your prompt!

### Option 2 — Use the Modelfile with Ollama

```bash
ollama create pixel -f ./Modelfile
ollama run pixel
```

## Recommended Models

| Model | Size | Notes |
|-------|------|-------|
| `mistral-7b-instruct` | 7B | Excellent creative prompt writing |
| `llama-3-8b-instruct` | 8B | Strong detail and creativity |
| `openchat-3.5` | 7B | Great instruction following |
| `nous-hermes-2-mistral-7b` | 7B | Very good at structured outputs |

## Compatible Image Generation Tools

After getting your prompt from Pixel, use it in:

- **[Stable Diffusion WebUI (AUTOMATIC1111)](https://github.com/AUTOMATIC1111/stable-diffusion-webui)**
- **[ComfyUI](https://github.com/comfyanonymous/ComfyUI)**
- **[InvokeAI](https://github.com/invoke-ai/InvokeAI)**
- **[DALL-E](https://openai.com/dall-e-3)** (via ChatGPT)
- **[Midjourney](https://midjourney.com)**

## Hardware Requirements

- **Minimum**: 8 GB RAM, any CPU
- **Recommended**: 16 GB RAM + GPU with 6 GB VRAM

## Tips

- Be as descriptive as possible about your vision — colors, mood, style, lighting.
- Ask Pixel to generate variations of the same concept for different styles.
- You can paste a generated prompt back and ask Pixel to refine or extend it.
- Specify the art style you want (e.g. "in the style of a renaissance painting" or "cyberpunk anime aesthetic").
