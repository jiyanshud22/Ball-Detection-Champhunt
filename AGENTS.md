# Ball-Detection-Champhunt

Computer-vision project (Python + OpenCV) that detects a cricket ball and its pitch
contact point in broadcast video. The "application" is two Jupyter notebooks:

- `ball_detection.ipynb` — detects the red cricket ball per frame (HSV color + contour
  circularity) and writes an annotated video.
- `Contact_Point_snapps.ipynb` — detects the frame where the ball contacts the green
  pitch, saves annotated frames, and stitches them into a video.

Bundled inputs: `in1.mp4`, `in2.mp4`. There is no app server, lint, or test suite.

## Cursor Cloud specific instructions

- The notebooks use hard-coded Google Colab paths (`/content/in1.mp4`, `/content/in2.mp4`,
  outputs under `/content/...`). They are NOT parameterized. To run them unmodified, first
  make those paths resolve, e.g.:
  ```bash
  sudo mkdir -p /content && sudo chown -R "$(id -u):$(id -g)" /content
  ln -sf /workspace/in1.mp4 /content/in1.mp4
  ln -sf /workspace/in2.mp4 /content/in2.mp4
  ```
  `/content` lives outside the repo and is not recreated by the update script, so redo this
  on a fresh VM before executing the notebooks.
- Run a notebook headlessly with:
  ```bash
  jupyter nbconvert --to notebook --execute --ExecutePreprocessor.timeout=600 \
    --output /tmp/out.ipynb ball_detection.ipynb
  ```
  `ball_detection.ipynb` writes `/content/processed_video.avi`;
  `Contact_Point_snapps.ipynb` writes `/content/annotated_contact_video.avi` plus JPGs in
  `/content/contact_frames/`.
- Use `opencv-python-headless` (no `libGL`/display in the VM). The code only does image
  processing — no `cv2.imshow` — so headless is sufficient.
- `jupyter`/`nbconvert` console scripts install to `~/.local/bin`; add it to `PATH` if the
  commands aren't found.
