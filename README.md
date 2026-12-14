# Two Souls, One Line — Cinematic Romantic Animation

<!-- markdownlint-disable -->
<p align="center">
  <img src="output/two_souls_one_line_preview.png" alt="Two Souls, One Line Preview" width="380" />
</p>

<p align="center">
  <strong>A 10-Second Generative Neon Line-Art Masterpiece in Python</strong><br>
  <em>Two elegant human profiles drawn by a single continuous line, uniting through a glowing heart on pure black.</em>
</p>

---

## ✨ Overview

**Two Souls, One Line** is a generative line-art animation designed, choreographed, and rendered entirely in Python. The piece embodies minimalist luxury romantic aesthetics: two facing human profiles drawn progressively with organic, human-feeling motion. As the souls connect, their shared line forms an intimate glowing heart, triggering a celestial spark and transitioning through radiant romantic neon colors.

The output contains **no interface, no menus, no text, no watermarks, and no background distractions** — strictly the animated artwork on pure black (`#000000`).

---

## 🎬 Technical Specifications

| Parameter | Specification | Status |
| :--- | :--- | :--- |
| **Canvas Dimensions** | `1080 × 1920` (9:16 Vertical / Mobile Portrait) | ✅ Verified |
| **Duration** | Exactly `10.0 seconds` | ✅ Verified |
| **Frame Rate** | `30 FPS` | ✅ Verified |
| **Total Frames** | Exactly `300 frames` (Frames 0 to 299) | ✅ Verified |
| **Background Color** | Pure Black (`#000000`, RGB `0, 0, 0`) | ✅ Verified |
| **Container Format** | MP4 (`output/two_souls_one_line.mp4`) | ✅ Verified |
| **Video Codec** | H.264 (libx264, High Profile, Level 4.2) | ✅ Verified |
| **Pixel Format** | `yuv420p` (Universal compatibility) | ✅ Verified |
| **Still Preview** | 1080×1920 PNG (`output/two_souls_one_line_preview.png`) | ✅ Verified |

---

## 🎨 Art Direction & Visual Design

- **Left Profile (Feminine Soul)**:
  - Flowing, organic hair framing the skull with negative space.
  - Smooth forehead, delicate brow arch, peaceful closed eyelid.
  - Refined nose bridge, upturned nasal tip, sensual vermilion lips, soft chin, and long graceful neck.
  - Primary color: Neon Rose-Pink (`#FF4FD8`).
- **Right Profile (Masculine Soul)**:
  - Clean, tapered hair contour and defined ear geometry.
  - Dignified masculine forehead, defined brow ridge, closed eye line.
  - Straight nasal bridge, firm lips, sculpted jawline, and collar contour.
  - Primary color: Soft Lavender / Violet (`#C8A2FF`).
- **The Romantic Connection & Glowing Heart**:
  - Positioned with an emotionally intimate, breathless gap between their lips.
  - A single continuous line connects their lower chests and ascends between their faces to trace a glowing heart.
- **Dynamic Romantic Color Shifting**:
  - Right after the heart completes ($t \ge 7.8\text{s}$), the neon outlines smoothly morph through a spectrum of romantic palettes (from rose-pink & lavender to passionate crimson-coral and luminous amethyst-violet).
- **Cinematic Neon Glow (3-Stage Compositing)**:
  1. *Broad Glow*: Low-opacity soft violet aura ($\sigma = 22.0$).
  2. *Medium Neon Aura*: Saturated luminous glow ($\sigma = 8.0$).
  3. *Sharp Foreground Line*: Crisp 2.0px stroke ($\sigma = 0.8$) with a white-hot pale pink core (`#FFE8FA`).

---

## ⏱️ Master 10-Second Timeline

```.txt
0.0s ─────── 1.0s ────────────── 3.0s ────────────── 5.0s ────────────── 7.0s ────── 7.8s ────── 8.5s ────── 10.0s
 │             │                   │                   │                   │          │        │          │
 ▼             ▼                   ▼                   ▼                   ▼          ▼        ▼          ▼
First Light  Feminine Soul      Masculine Soul       Almost Touching     Heart Completes   Ripple   Final Glow Reveal
(Center Dot) (Hair & Profile)   (Neck & Face)        (Loops Between)     (Star Sparkle)    Pulse    (Color Shift Hold)
```

- **0.0–1.0s (The First Light)**: Screen starts pure black. At $t=0.15\text{s}$, a tiny neon-pink point of light awakens at the center, glowing gently and tracing an elegant arc toward the woman's crown.
- **1.0–3.0s (The First Soul)**: The feminine face profile gradually draws itself from the glowing line. The forehead, nose, lips, chin, neck, and cascading hair appear progressively along their true vector paths, led by glowing pen tips.
- **3.0–5.0s (The Second Soul)**: A continuous arc sweeps across the chest into the masculine profile. The throat, jawline, chin, lips, nose, brow, and hair contour emerge in soft lavender facing the feminine soul.
- **5.0–7.0s (Almost Touching)**: An intimate line extends from between their lips into the central space, beginning the heart outline.
- **7.0–8.5s (One Heart & Sparkle Bloom)**: The stroke smoothly completes the heart outline at $t=7.8\text{s}$. A brilliant celestial sparkle and anamorphic bloom ignite at the connection point, sending a warm pulse of light rippling outward along the line.
- **8.5–10.0s (The Final Reveal & Color Shift)**: All strokes are complete. The artwork performs a subtle, breathing glow pulse while smoothly shifting into passionate crimson and celestial amethyst hues, holding cleanly on black until the 300th frame.

---

## 🚀 Quick Start & Usage

### 1. Render Video & Auto-Show

Generate the complete animation and automatically display it on screen:

```bash
python main.py
```

 Renders all 300 frames with anti-aliasing and 3-stage glow.
 Encodes high-quality H.264 `output/two_souls_one_line.mp4`.
 Saves still artwork `output/two_souls_one_line_preview.png`.
 **Automatically opens the live animation on your screen upon completion.**

### 2. Live Browser Canvas (Zero Interface)

For a pure black screen real-time canvas animation with dynamic color cycling:

```bash
python -m http.server 8000
```

Open **[http://localhost:8000](http://localhost:8000)** in any browser:

- `Click` or `Space`: Replay from the beginning.
- `F`: Toggle true edge-to-edge fullscreen.
- Automatically loops infinitely every 10 seconds.

### 3. Native Desktop Window

Run the borderless player on desktop:

```bash
python live_play.py
```

- `F`: Toggle Fullscreen
- `R`: Replay
- `Q` or `ESC`: Quit

---

## 📁 Repository Structure

```text
├── main.py                  # Master rendering engine (produces MP4 and auto-opens live player)
├── artwork_data.py          # Precomputed vector strokes with arc-length parameterization
├── live_play.py             # Native desktop borderless player (OpenCV, pure black window)
├── index.html               # Pure black live canvas web player (HTML5 Canvas + WebGL glow)
├── strokes_data.js          # JavaScript vector dataset for real-time browser rendering
├── output/
│   ├── two_souls_one_line.mp4          # Final 10-second 1080x1920 MP4 video (H.264/yuv420p)
│   └── two_souls_one_line_preview.png  # High-resolution PNG preview of the completed artwork
└── README.md                # Project documentation
```

---

## 🛠️ Technology Stack

- **Python 3.11+**
- **NumPy**: Arc-length calculation, parameterization, and multi-dimensional array operations.
- **OpenCV (cv2)**: Sub-pixel line antialiasing (`LINE_AA`), Gaussian neon glow filters, and frame processing.
- **FFmpeg (`imageio-ffmpeg`)**: Lossless raw frame pipe & broadcast-quality H.264 / `yuv420p` encoding.
- **HTML5 Canvas & Vanilla JS**: Real-time 60 FPS vector drawing and chromatic hue rotation engine.

---

<p align="center">
  <em>"Two souls drawn toward each other through glowing lines, united forever by a single heart."</em>
</p>
