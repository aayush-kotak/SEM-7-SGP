# FS-TTS 🗣️⚡  
Fast & Lightweight Neural Text-To-Speech System

FS-TTS is a high-performance Text-to-Speech (TTS) system that converts text into natural-sounding speech in real-time.  
It focuses on **fast inference**, **high speech quality**, and **lightweight deployment** — suitable for assistants, bots, and offline applications.

---

## 🚀 Features

- ⚡ Real-time TTS generation
- 🧠 Neural encoder-decoder architecture (FastSpeech / Tacotron-style)
- 🔊 Supports HiFi-GAN / WaveGlow / MelGAN vocoders
- 👥 Optional multi-speaker mode & voice cloning
- 💻 Train & run locally
- 📦 Exportable for edge/embedded devices (coming soon)

---

## 🧠 Architecture Pipeline


---

## 📝 Dataset Format

Training data requires a `metadata.csv` formatted as:


✅ Clean audio + ✅ accurate transcripts = 🎙️ better quality

---

## ⚙️ Installation

```bash
git clone https://github.com/<your-username>/FS-TTS.git
cd FS-TTS
pip install -r requirements.txt
