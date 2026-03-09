<html>
<body>
<!--StartFragment--><html><head></head><body><p>Yes — a <strong>60-second AI film prototype</strong> with <strong>story + script + screenplay + camera shots + images/video + voice + music</strong> is <strong>very achievable</strong> on:</p><ul><li><p>✅ <strong>Local laptop (CPU)</strong></p></li><li><p>✅ <strong>GitHub Actions (self-hosted runner)</strong></p></li></ul><p>For a prototype, the <strong>simplest and most reliable approach</strong> is a <strong>single Python pipeline</strong> that runs everything end-to-end.</p><p>Below is a <strong>practical design that actually works</strong>.</p><hr><h1>🎬 60-Second AI Film Prototype</h1><h3>Target output</h3><ul><li><p>Duration: <strong>~60 seconds</strong></p></li><li><p>Scenes: <strong>3</strong></p></li><li><p>Shots: <strong>2 per scene</strong></p></li><li><p>Shot duration: <strong>~10 sec</strong></p></li></ul><pre><code>Scene 1 – Intro
Scene 2 – Conflict
Scene 3 – Resolution
</code></pre><p>Total: <strong>6 shots</strong></p><hr><h1>🧠 Pipeline Overview</h1><pre><code>IDEA
 ↓
Story + Script (LLM)
 ↓
Screenplay + camera shots
 ↓
Generate images (SD)
 ↓
Create cinematic motion
 ↓
Voice narration
 ↓
Generate music
 ↓
Stitch everything
 ↓
final_film.mp4
</code></pre><p>Everything automated.</p><hr><h1>📂 Project Structure</h1><pre><code>ai-film-prototype/

pipeline/
  generate_story.py
  generate_images.py
  create_video.py
  generate_voice.py
  generate_music.py
  assemble_film.py

assets/
  images/
  shots/
  audio/

output/
  final_film.mp4
</code></pre><hr><h1>1️⃣ Generate Story + Screenplay</h1><p>Use a <strong>local LLM via Ollama</strong>.</p><p>Install:</p><pre><code>ollama run mistral
</code></pre><p>Example script:</p><pre><code class="language-python">import json
import ollama

prompt = """
Write a 60 second short film.

Structure:
3 scenes
Each scene 2 camera shots

Return JSON:
scene, shot, camera_angle, description, narration
"""

response = ollama.chat(
    model="mistral",
    messages=[{"role":"user","content":prompt}]
)

print(response['message']['content'])
</code></pre><p>Example result:</p><pre><code>Scene 1:
Shot 1: Wide shot – lonely street at night
Shot 2: Close up – man walking slowly
Narration: "On a silent night..."
</code></pre><hr><h1>2️⃣ Generate Cinematic Images</h1><p>Using <strong>Stable Diffusion 1.5</strong></p><pre><code class="language-python">from diffusers import StableDiffusionPipeline
import torch

pipe = StableDiffusionPipeline.from_pretrained(
"runwayml/stable-diffusion-v1-5"
).to("cpu")

image = pipe(
"cinematic lonely man walking on empty street at night, realistic film lighting, 35mm lens"
).images[0]

image.save("assets/images/shot1.png")
</code></pre><p>Generate <strong>6 images</strong>.</p><hr><h1>3️⃣ Convert Images → Video Shots</h1><p>Use <strong>OpenCV</strong>.</p><pre><code class="language-python">import cv2

def image_to_video(img_path, out_path):

    img = cv2.imread(img_path)
    h,w,_ = img.shape

    video = cv2.VideoWriter(
        out_path,
        cv2.VideoWriter_fourcc(*'mp4v'),
        24,
        (w,h)
    )

    for i in range(240):
        video.write(img)

    video.release()
</code></pre><p>Each shot = <strong>10 seconds</strong>.</p><hr><h1>4️⃣ Voice Narration</h1><p>Using <strong>Coqui TTS</strong></p><p>Install:</p><pre><code>pip install TTS
</code></pre><p>Script:</p><pre><code class="language-python">from TTS.api import TTS

tts = TTS(model_name="tts_models/en/ljspeech/tacotron2-DDC")

tts.tts_to_file(
text="On a silent night, a man walks through memories.",
file_path="assets/audio/narration.wav"
)
</code></pre><hr><h1>5️⃣ Generate Background Music</h1><p>Use <strong>MusicGen</strong></p><pre><code class="language-python">from audiocraft.models import MusicGen
from audiocraft.data.audio import audio_write

model = MusicGen.get_pretrained('facebook/musicgen-small')

model.set_generation_params(duration=60)

wav = model.generate(["sad cinematic piano soundtrack"])

audio_write(
"assets/audio/music",
wav[0].cpu(),
model.sample_rate
)
</code></pre><hr><h1>6️⃣ Assemble the Film</h1><p>Use <strong>MoviePy</strong>.</p><pre><code class="language-python">from moviepy.editor import *

shots = [
"assets/shots/shot1.mp4",
"assets/shots/shot2.mp4",
"assets/shots/shot3.mp4"
]

clips = [VideoFileClip(s) for s in shots]

video = concatenate_videoclips(clips)

voice = AudioFileClip("assets/audio/narration.wav")
music = AudioFileClip("assets/audio/music.wav").volumex(0.3)

final_audio = CompositeAudioClip([voice, music])

video = video.set_audio(final_audio)

video.write_videofile("output/final_film.mp4")
</code></pre><hr><h1>⚙️ GitHub Actions Automation</h1><p>If you want CI/CD style filmmaking:</p><p><code inline="">.github/workflows/film.yml</code></p><pre><code class="language-yaml">name: AI Film

on:
  workflow_dispatch:

jobs:
  film:
    runs-on: self-hosted

    steps:
      - uses: actions/checkout@v4

      - name: Install deps
        run: pip install -r requirements.txt

      - name: Generate story
        run: python pipeline/generate_story.py

      - name: Generate images
        run: python pipeline/generate_images.py

      - name: Create shots
        run: python pipeline/create_video.py

      - name: Voice
        run: python pipeline/generate_voice.py

      - name: Music
        run: python pipeline/generate_music.py

      - name: Assemble film
        run: python pipeline/assemble_film.py
</code></pre><hr><h1>⏱ Expected Runtime (CPU)</h1>
Task | Time
-- | --
Story generation | 10 sec
Images (6) | 10–15 min
Voice | 1 min
Music | 2–3 min
Editing | 30 sec

<p>Total: <strong>~20 minutes</strong></p><hr><h1>🎥 Final Result</h1><p>You get:</p><pre><code>final_film.mp4
</code></pre><p>Contains:</p><p>✅ Story<br>✅ Screenplay<br>✅ Camera shots<br>✅ Cinematic visuals<br>✅ Voice narration<br>✅ Background music<br>✅ ~60 sec film</p><hr>
</body>
</html>