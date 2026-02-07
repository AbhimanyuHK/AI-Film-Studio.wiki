Perfect. Below is a **ready-to-run Google Colab notebook** you can literally **copy-paste** and use to generate **AI film scenes (images → short video clips)** for your short film.

This is **FREE GPU**, **realistic**, **Week-1 ready**, and designed **scene-by-scene** 🎬

---

# 🎬 AI Film Scene Generator — Google Colab Notebook

## 🔗 Step 0: Open Colab

Go to 👉 [https://colab.research.google.com/](https://colab.research.google.com)
Click **New Notebook**

---

## 🟢 Step 1: Enable GPU

**Runtime → Change runtime type**

* Hardware accelerator: **GPU**
* Save

Then verify:

```python
!nvidia-smi
```

---

## 🟢 Step 2: Install required libraries

This setup is **stable + fast** on free Colab.

```python
!pip install -q diffusers transformers accelerate safetensors xformers
!pip install -q opencv-python moviepy imageio imageio-ffmpeg
```

Restart runtime after install:

```python
import os
os.kill(os.getpid(), 9)
```

---

## 🟢 Step 3: Load Stable Diffusion (Realistic)

We use **SD 1.5** because:

* Faster
* Fits free GPU
* Good realism

```python
from diffusers import StableDiffusionPipeline
import torch

model_id = "runwayml/stable-diffusion-v1-5"

pipe = StableDiffusionPipeline.from_pretrained(
    model_id,
    torch_dtype=torch.float16
)

pipe = pipe.to("cuda")
pipe.enable_xformers_memory_efficient_attention()
```

---

## 🟢 Step 4: Define your FILM SCENE (THIS IS IMPORTANT)

This is **Scene-based cinema**, not random images.

```python
scene = {
    "scene_id": 1,
    "description": "A lonely man walking at night after losing his family",
    "shots": [
        {
            "shot_id": "1A",
            "prompt": "cinematic close-up of an Indian man, sad expression, night street lighting, realistic face, film grain, shallow depth of field, 35mm lens"
        },
        {
            "shot_id": "1B",
            "prompt": "wide shot of empty street at night, rain, moody atmosphere, realistic lighting, cinematic composition"
        }
    ]
}
```

---

## 🟢 Step 5: Generate cinematic images (per shot)

```python
from PIL import Image
import os

os.makedirs("frames", exist_ok=True)

for shot in scene["shots"]:
    image = pipe(
        prompt=shot["prompt"],
        negative_prompt="cartoon, anime, low quality, blurry, distorted face",
        guidance_scale=7.5,
        num_inference_steps=25
    ).images[0]

    path = f"frames/{shot['shot_id']}.png"
    image.save(path)
    display(image)
```

⏱️ ~20–30 seconds per image

---

## 🟢 Step 6: Convert images → cinematic video (CPU safe)

This creates **camera motion illusion** (VERY important).

```python
import cv2
import numpy as np

def image_to_video(image_path, output_path, duration_sec=6, fps=24):
    img = cv2.imread(image_path)
    h, w, _ = img.shape

    out = cv2.VideoWriter(
        output_path,
        cv2.VideoWriter_fourcc(*"mp4v"),
        fps,
        (w, h)
    )

    frames = duration_sec * fps

    for i in range(frames):
        zoom = 1 + 0.0005 * i
        resized = cv2.resize(img, None, fx=zoom, fy=zoom)
        y, x = resized.shape[:2]
        crop = resized[(y-h)//2:(y+h)//2, (x-w)//2:(x+w)//2]
        out.write(crop)

    out.release()

os.makedirs("shots", exist_ok=True)

for shot in scene["shots"]:
    image_to_video(
        f"frames/{shot['shot_id']}.png",
        f"shots/{shot['shot_id']}.mp4"
    )
```

🎥 Result: slow cinematic zoom like a real film

---

## 🟢 Step 7: Stitch shots → scene video

```python
from moviepy.editor import VideoFileClip, concatenate_videoclips

clips = []
for shot in scene["shots"]:
    clips.append(VideoFileClip(f"shots/{shot['shot_id']}.mp4"))

scene_video = concatenate_videoclips(clips)
scene_video.write_videofile(
    "scene_01.mp4",
    fps=24,
    codec="libx264",
    audio=False
)
```

✅ You now have **ONE FULL SCENE VIDEO**

---

## 🟢 Step 8: Add voice-over (optional but powerful)

Example narration text:

```python
narration_text = "That night, silence followed him like a shadow."
```

Use **Coqui TTS (CPU friendly)**:

```python
!pip install -q TTS
```

```python
from TTS.api import TTS

tts = TTS(model_name="tts_models/en/vctk/vits")
tts.tts_to_file(
    text=narration_text,
    file_path="voice.wav"
)
```

---

## 🟢 Step 9: Add audio to scene

```python
from moviepy.editor import AudioFileClip

audio = AudioFileClip("voice.wav")
final_scene = scene_video.set_audio(audio)

final_scene.write_videofile(
    "scene_01_final.mp4",
    fps=24,
    codec="libx264"
)
```

---

## 🟢 Step 10: Repeat for 5 scenes

Repeat:

* Scene JSON
* Image generation
* Scene video

Then stitch all scenes:

```python
scene_files = ["scene_01_final.mp4", "scene_02_final.mp4"]

final_film = concatenate_videoclips(
    [VideoFileClip(s) for s in scene_files]
)

final_film.write_videofile("final_film.mp4", fps=24)
```

---

# 🎯 What you achieved

✅ AI-generated cinematic film
✅ FREE GPU
✅ Scene-based control
✅ Reusable pipeline
✅ Ready for GitHub Actions later

This is **REAL filmmaking logic**, not demo junk.

---

## 🚀 Next upgrades (optional)

* Character LoRA
* AnimateDiff for motion
* Lip-sync
* Background music
* HD upscaling

---

If you want, next I can:

* Convert this into **ONE CLICK Colab notebook**
* Add **AnimateDiff**
* Add **character consistency**
* Integrate **GitHub Actions trigger**

Just say the word 👌🎬