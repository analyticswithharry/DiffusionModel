# Diffusion Model Workbench

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Lab-F37626?logo=jupyter&logoColor=white)
![ComfyUI](https://img.shields.io/badge/Backend-ComfyUI-1F2937)
![Diffusion](https://img.shields.io/badge/Models-Diffusion-6D28D9)
![GGUF](https://img.shields.io/badge/Format-GGUF%20%7C%20safetensors-0EA5E9)
![macOS](https://img.shields.io/badge/Platform-macOS%20Apple%20Silicon-000000?logo=apple&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active-22C55E)

A clean, class-based Jupyter workbench for running, testing and comparing diffusion models locally. The goal is one consistent way to validate model files, connect to an inference backend, generate, cache and export results, whatever the model family.

## Scope

This project aims to cover diffusion models across modalities. Each family plugs into the same pipeline: validate files, connect backend, build graph, generate, cache, export.

| Family                       | Status      |
| ---------------------------- | ----------- |
| Text-to-video                | Implemented |
| Image-to-video               | Planned     |
| Text-to-image                | Planned     |
| Image-to-image / inpainting  | Planned     |
| LoRA and distilled sampling  | Implemented |
| Audio and other modalities   | Planned     |

## Features

- Folder inspection with a size-annotated tree
- File validation: detects fake downloads (HTML saved as a model file), checks format headers and metadata
- Automatic backend setup: install, start, stop and health-check a local ComfyUI server
- Workflow discovery: reads the server's node list and maps your files to it, with clear error messages
- Quantised model support (GGUF) alongside safetensors
- Distilled LoRA support for fast, low-step generation
- Result caching: the same prompt and settings reuse the saved output instead of regenerating
- Export to MP4 and GIF, with skip-if-exists logic
- Multi-shot storyboards joined into one video
- Offline self-tests

## Project structure

```
project/
├── notebook.ipynb            # all classes and example cells
├── extra_model_paths.yaml    # written automatically, points the backend at these folders
├── model/                    # diffusion model files
├── text-encoder/             # text encoder files
├── vae/                      # VAE files
├── loras/                    # LoRA files
└── outputs/                  # generated videos, MP4/GIF exports, cache_index.json
```

## Requirements

- Apple Silicon Mac (developed on an M3) or any machine that can run ComfyUI
- Python 3.10 or newer, in a virtual environment
- Git
- Several GB of free disk space for model files

## Quick start

1. Clone the repository and open the project folder.

```bash
git clone <your-repo-url>
cd <your-repo-folder>
```

2. Create an environment and install the notebook tools.

```bash
python -m venv dev_env
source dev_env/bin/activate
pip install notebook gguf pillow imageio-ffmpeg
```

3. Put your model files in `model/`, `text-encoder/` and `vae/`. Set the file names in the `Settings` class.

4. Start Jupyter and run the cells in order.

```bash
jupyter lab
```

5. Set up once, then generate.

```python
app = get_app()          # validates files, starts the backend, resolves nodes

result = app.make_video("A grey cat sleeps on a blanket, warm morning light. Static camera.", seed=1)
mp4 = exporter.to_mp4(result.path)
```

## Cell order

Run these in order after a kernel restart. Everything is safe to re-run.

1. Classes cell (settings, validation, backend client, workflow builder, generator)
2. Cached app cell
3. Exporter cell
4. `app = get_app()`
5. Your generation or storyboard cells

## Settings

All paths, file names and URLs live in `Settings`. Generation values live in `GenParams`.

| Parameter    | Meaning                                              | Notes                              |
| ------------ | ---------------------------------------------------- | ---------------------------------- |
| `width`      | Output width in pixels                               | Multiple of 16                     |
| `height`     | Output height in pixels                              | Multiple of 16                     |
| `frames`     | Number of frames                                     | Must be 4n+1, for example 17, 49, 81 |
| `steps`      | Sampling steps                                       | Few steps with a distilled LoRA    |
| `cfg`        | Guidance scale                                       | 1.0 for distilled sampling         |
| `shift`      | Sampling shift                                       | Model dependent                    |
| `sampler`    | Sampler name                                         | Try an alternative if output is noisy |
| `seed`       | Random seed                                          | Same seed gives the same result    |
| `fps`        | Frames per second                                    |                                    |

Frame count and duration: `seconds = frames / fps`. Longer clips cost much more time and memory, so generate several short shots and join them.

## Caching and exports

- Generation is cached by prompt and settings in `outputs/cache_index.json`. Use `new=True` to force a fresh result.
- Exports are skipped if the output file already exists and is newer than its source. Use `overwrite=True` to redo one.

```python
mp4 = exporter.to_mp4(result.path)
gif = story_export.to_gif(mp4)
```

## Storyboards

Describe each shot separately and join them. Keep one simple action per shot.

```python
story = Storyboard(batch, SHOTS)
final_video = story.run()
```

## Tests

```python
SelfTests(app.settings, app=app).run()
```

Most tests run offline. The smoke test generates a very small clip if the backend is connected.

## Troubleshooting

| Problem                                   | Fix                                                                 |
| ----------------------------------------- | ------------------------------------------------------------------- |
| `NameError` for a class or `app`          | Run the earlier cells in the order above                            |
| File reported as not a valid model file   | The download saved an error page. Re-download using the full file URL |
| Backend cannot see a model or LoRA        | Stop it fully and run setup again so it reloads the paths config    |
| 404 on a download                         | The file name or URL is wrong. Check the repository file list       |
| Out of memory                             | Lower resolution or frame count                                     |
| Export says ffmpeg not found              | `pip install imageio-ffmpeg`, then restart the kernel               |

## Repository hygiene

Do not commit model files. Add this to `.gitignore`:

```
model/
text-encoder/
vae/
loras/
outputs/
*.gguf
*.safetensors
```

## Notes

- Results on small, quantised models are plain and short. Treat outputs as experiments, not production renders.
- Timings depend on your hardware. Measure on your own machine before choosing resolution and length.
- Check the license of every model, LoRA and node pack you use before redistributing anything.

## Credits

- ComfyUI and its custom node authors
- The authors and quantisers of the diffusion models, text encoders, VAEs and LoRAs you use
- Author: Hemant Thapa

## License

Add your license here (for example MIT for the code in this repository). Model files keep their own licenses.
