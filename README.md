# cv-pendulum-tracker

Nonlinear gravity pendulum tracker plotting displacement and dominant frequency.

Live deployment: https://tanayprobo.github.io/cv-pendulum-tracker/

## Web (Full-Window)

Open the deployment URL above in a modern browser. Runs client-side with zero external dependencies using live camera (`Camera` / `Flip` / `Mirror`), image/video upload (or drag-and-drop), or a built-in domain-matched physics simulation (`Sim`).

- `H`: Toggle HUD visibility
- `Space`: Hold to compare raw input
- `P`: Pause / resume
- `M`: Mirror camera
- `S`: Save PNG snapshot
- `F`: Fullscreen

## Local CLI (Python + OpenCV)

```bash
git clone https://github.com/tanayProbo/cv-pendulum-tracker.git
cd cv-pendulum-tracker
pip install -r requirements.txt
python main.py
```

Options:

```bash
python main.py --fullscreen
python main.py --input path/to/video_or_image
python main.py --sim --save-frame output.png --max-frames 30
```

CLI controls:

- `r`: Clear waveform
- `f`: Toggle fullscreen
- `s`: Save snapshot PNG
- `q` / `Esc`: Quit

## License

MIT
