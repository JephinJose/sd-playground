# Stable Diffusion Playground

A notebook walkthrough of Stable Diffusion 1.5 through the `diffusers` library: text to image, prompt weighting, img2img, and negative prompts.

## Setup

```bash
pip install -r requirements.txt
jupyter lab
```

Open `explore.ipynb`. The first run downloads about 4GB of model weights.

## What's in here

- Text to image with `runwayml/stable-diffusion-v1-5`
- Negative prompts (things like "blurry, low quality, deformed" cut down on bad generations)
- A guidance scale sweep across a few values
- img2img starting from a sketch
- Seed locking for reproducible generations

## Hardware

- M1 Mac: works with `device="mps"`
- A T4 on Colab is faster and the free tier is enough
- SDXL is also worth trying if you have more VRAM to spare

## Not run

This needs a multi-gigabyte model download and a GPU or Apple Silicon Metal backend to run in reasonable time. It wasn't executed in this environment. The notebook code has been reviewed and cleaned up but not verified end to end here.
