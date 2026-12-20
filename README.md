<div align="center">

# Diffusion Model Workbench

A clean, class-based notebook for running, testing and comparing diffusion models locally.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Lab-F37626?logo=jupyter&logoColor=white)
![ComfyUI](https://img.shields.io/badge/Backend-ComfyUI-1F2937)
![Diffusion](https://img.shields.io/badge/Models-Diffusion-6D28D9)
![Quantised](https://img.shields.io/badge/Format-GGUF%20%7C%20safetensors-0EA5E9)
![macOS](https://img.shields.io/badge/Platform-Apple%20Silicon-000000?logo=apple&logoColor=white)

</div>

---

## About

I am covering diffusion models in this project: how to load them, run them, tune them and compare them, all from one tidy Jupyter workflow. The aim is a single consistent pipeline that works across model families, so trying a new model means changing settings, not rewriting code.

Video generation is the first area working end to end. I am extending the same pipeline to the other diffusion model families.

## What I am covering

| Area                          | Status      |
| ----------------------------- | ----------- |
| Text-to-video                 | Working     |
| Distilled and LoRA sampling   | Working     |
| Image-to-video                | In progress |
| Text-to-image                 | In progress |
| Image-to-image and inpainting | Planned     |
| Other diffusion modalities    | Planned     |

## Highlights

- **Clean architecture:** every part is a small class with one job, from settings to generation
- **File validation:** catches broken or fake model downloads before they waste your time
- **Local backend control:** install, start, stop and health-check the inference server from the notebook
- **Quantised model support:** works with compact model formats for laptops
- **Fast sampling:** supports distilled LoRAs for low-step generation
- **Smart caching:** the same prompt and settings reuse saved results instead of regenerating
- **Export:** MP4 and GIF, skipping work that is already done
- **Storyboards:** build longer videos by joining several short shots
- **Self-tests:** quick offline checks that the code is healthy

## Quick start

```bash
pip install notebook gguf pillow imageio-ffmpeg
jupyter lab
```

Open the notebook, run the setup cells in order, then:

```python
app = get_app()

result = app.make_video(
    "A grey cat sleeps on a blanket, warm morning light. Static camera.",
    seed=1,
)

mp4 = exporter.to_mp4(result.path)
```

## Key settings

| Setting  | What it does                           |
| -------- | -------------------------------------- |
| `width`, `height` | Output size, multiples of 16  |
| `frames` | Clip length, must be 4n+1              |
| `steps`  | Sampling steps                         |
| `cfg`    | Guidance strength                      |
| `seed`   | Same seed gives the same result        |

Duration in seconds is `frames / fps`. Longer clips cost much more time and memory, so I build long videos from several short shots.

## Notes

- Small quantised models give simple, short results. Treat outputs as experiments.
- Timings depend on your hardware, so measure on your own machine.
- Check the license of every model and tool before redistributing anything.

## Credits

Thanks to the ComfyUI community and to the authors of the diffusion models, LoRAs and tools this project builds on.

**Author:** Hemant Thapa
