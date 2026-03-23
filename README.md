# 🎭 Face Fusion — AI Video Face Swap

Swap any face into any video using state-of-the-art AI. Built on **InsightFace**, **inswapper_128**, and **GFPGAN** — runs seamlessly on Kaggle GPU or any CUDA-enabled environment.

---

## ✨ What It Does

Upload a single clear photo of a face, point it at a YouTube video (or upload your own), and the pipeline replaces **every detected face** in the video with your source face — enhanced, sharpened, and re-merged with the original audio.

**Demo pipeline:**

```
Source Face Photo → InsightFace Embedding
       ↓
Target Video (YouTube URL or upload)
       ↓
Per-frame: Face Detection → Swap (inswapper_128) → GFPGAN Enhancement
       ↓
Audio Merge (ffmpeg) → Final MP4
```

---

## 🧰 Tech Stack

| Component | Role |
|---|---|
| [InsightFace](https://github.com/deepinsight/insightface) `buffalo_l` | Face detection + recognition |
| `inswapper_128.onnx` | Neural face-swap model |
| [GFPGAN v1.4](https://github.com/TencentARC/GFPGAN) | Face restoration & enhancement |
| OpenCV | Frame-level video I/O |
| ffmpeg | Video codec conversion + audio merge |
| yt-dlp | YouTube video download |
| Gradio | Interactive UI |
| ONNX Runtime (GPU) | GPU-accelerated inference |

---

## 🚀 Quickstart (Kaggle)

1. **Open the notebook** in Kaggle with GPU accelerator enabled (P100 / T4)
2. **Run Cell 1** — installs packages + downloads models (~1 min)
3. **Run Cell 2** — set your source face path + YouTube URL, downloads & trims video
4. **Run Cell 3** — processes all frames and outputs `face_swapped_output.mp4`
5. **Optional — Run Cell 4** — launches a Gradio UI for interactive use

> ⚡ Processes ~12 frames/second on a T4 GPU

---

## 🖥️ Gradio UI

Cell 4 launches a fully interactive web UI:

- 📸 Upload a source face image
- 🔗 Paste a YouTube URL **or** upload a video file
- ✂️ Trim to first N seconds (faster iteration)
- 🚀 Click **Run Face Swap**
- 📥 Download the output video

---

## 📦 Dependencies

```
insightface==0.7.3
onnxruntime-gpu
opencv-python-headless
gfpgan
tqdm
huggingface_hub
yt-dlp
gradio
ffmpeg (system)
```

---

## 📁 Directory Structure (Kaggle)

```
/kaggle/working/
├── models/
│   ├── inswapper_128.onnx     ← auto-downloaded from HuggingFace
│   └── GFPGANv1.4.pth         ← auto-downloaded from GitHub releases
├── inputs/
│   ├── source_face.jpg
│   └── target_video.mp4
├── outputs/
│   └── face_swapped_output.mp4
└── temp/
    └── (intermediate files)
```

---

## 💡 Tips for Best Results

- Use a **clear, front-facing photo** — no sunglasses, hats, or heavy shadows
- Plain or neutral background works best for the source photo
- Keep target videos **under 30 seconds** for fast iteration
- The model swaps **all detected faces** in each frame — use videos with a single face for cleaner results
- Enable GFPGAN enhancement (`ENABLE_ENHANCEMENT = True`) for significantly sharper output

---

## ⚠️ Disclaimer

This project is intended for **creative, educational, and research purposes only**.
Do not use this tool to create deceptive, harmful, or non-consensual content.
Always obtain permission before using someone's likeness.

---

## 🙏 Credits

- [deepinsight/insightface](https://github.com/deepinsight/insightface) — face analysis & swap backbone
- [TencentARC/GFPGAN](https://github.com/TencentARC/GFPGAN) — face restoration
- [ezioruan/inswapper_128.onnx](https://huggingface.co/ezioruan/inswapper_128.onnx) — swap model weights

---

*Made with ❤️ by [Aastha Malik](https://github.com/aastha-malik)*
