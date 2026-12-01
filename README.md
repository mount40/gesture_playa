# gesture_playa

A media player you control by holding up fingers to a webcam (2021).

- `gesture_playa.py` learns the background with a running average, segments the
  hand by background subtraction and thresholding, finds its contour and convex
  hull, and counts extended fingers.
- `media_player.py` is a small PyQt5 video player. Holding up five fingers
  toggles playback. Recognition runs on its own thread so the player stays
  responsive.

## Run

```bash
pip install -r requirements.txt
python gesture_playa.py
```

Keep the camera still and the hand out of frame for the first 30 frames, while
the background model calibrates.
