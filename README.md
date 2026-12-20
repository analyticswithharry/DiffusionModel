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

## Technology

| Layer                | Technology                          | Role                                                              |
| -------------------- | ----------------------------------- | ----------------------------------------------------------------- |
| Interface            | Jupyter Lab                         | Interactive notebook where every step is a cell                   |
| Language             | Python, dataclasses, classes        | Small single-purpose classes with validated settings              |
| Inference backend    | ComfyUI, driven through its HTTP API | Runs the diffusion graph; the notebook sends it a workflow         |
| Model formats        | GGUF and safetensors                | Quantised files for laptop memory limits, standard files for other parts |
| Fast sampling        | Distilled LoRA                      | Few sampling steps with guidance disabled, much cheaper per video |
| Text understanding   | Text encoder                        | Turns the prompt into conditioning for the diffusion model        |
| Decoding             | VAE                                 | Converts the generated latent into video frames                   |
| Media handling       | Pillow, ffmpeg                      | Reads animated output and exports MP4 and GIF                     |
| Hardware acceleration | Apple Metal (MPS) with CPU fallback | Uses the Apple GPU where operations are supported                 |

## Pipeline

Every generation follows the same stages, whatever the model.

```mermaid
flowchart LR
    A[Validate files] --> B[Start or connect backend]
    B --> C[Discover available nodes]
    C --> D[Build workflow graph]
    D --> E[Sample and decode]
    E --> F[Cache result]
    F --> G[Export MP4 / GIF]
    G --> H[Join shots into a storyboard]
```

1. **Validate files:** checks that each model file is real, the right size and the right format, so a broken download is caught immediately.
2. **Start or connect backend:** launches a local ComfyUI server if none is running, and waits until it responds.
3. **Discover nodes:** asks the server what it supports and matches my files to its loaders, with clear errors if something is missing.
4. **Build the graph:** text encoder and diffusion model, optional LoRA, sampling shift, sampler, then VAE decode.
5. **Sample and decode:** the backend runs the job while the notebook prints progress.
6. **Cache:** results are stored by prompt and settings, so repeating a cell returns the saved output instead of regenerating.
7. **Export:** converts the animated output into MP4 or GIF, skipping files that are already up to date.
8. **Storyboard:** several short shots are generated separately and joined into one longer video.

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

## Highlights

- **Clean architecture:** each part is a small class with one job, from settings to generation
- **File validation:** catches broken or fake model downloads before they waste your time
- **Local backend control:** install, start, stop and health-check the inference server from the notebook
- **Quantised model support:** works with compact model formats for laptops
- **Fast sampling:** supports distilled LoRAs for low-step generation
- **Smart caching:** the same prompt and settings reuse saved results
- **Export:** MP4 and GIF, skipping work that is already done
- **Storyboards:** build longer videos by joining several short shots
- **Self-tests:** quick offline checks that the code is healthy

## Key settings

| Setting             | What it does                            |
| ------------------- | --------------------------------------- |
| `width`, `height`   | Output size, multiples of 16            |
| `frames`            | Clip length, must be 4n+1               |
| `steps`             | Sampling steps                          |
| `cfg`               | Guidance strength                       |
| `seed`              | Same seed gives the same result         |

Duration in seconds is `frames / fps`. Longer clips cost much more time and memory, so I build long videos from several short shots.

## Notes

- Small quantised models give simple, short results. Treat outputs as experiments.
- Timings depend on your hardware, so measure on your own machine.
- Check the license of every model and tool before redistributing anything.

## Credits

Thanks to the ComfyUI community and to the authors of the diffusion models, LoRAs and tools this project builds on.
