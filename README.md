# Hand Shape Studio

Create, drag, resize, and rotate on-screen shapes using nothing but your
webcam and your bare hands — built on OpenCV + MediaPipe hand tracking.

## Setup

```bash
pip install -r requirements.txt
python hand_shape_studio.py
```

Requires a webcam. Tested with Python 3.9–3.12 (MediaPipe doesn't yet support
every Python version, so if install fails, try Python 3.10 or 3.11).

## Gestures

| Gesture | Effect |
|---|---|
| Pinch (thumb + index tip together) on empty space | Spawns a new shape and grabs it |
| Pinch on an existing shape | Grabs and drags it |
| Release the pinch | Drops the shape where it is |
| Make a fist | Cycles the "next shape to spawn" (circle → square → triangle) |
| Pinch with **both hands** near the same shape, then spread hands apart/together | Resizes the shape |
| Twist both pinching hands around each other | Rotates the shape |
| Move both pinching hands together | Drags with two hands |

## Keyboard

- `1`-`5` — set the color used for newly spawned shapes
- `c` — clear all shapes
- `h` — toggle the help overlay
- `q` / `ESC` — quit

## How it works (for when you want to extend it)

- `analyze_hand()` turns raw MediaPipe landmarks into three signals per hand:
  `is_pinching`, `is_fist`, and a scale-normalized `pinch_point`. Normalizing
  pinch distance by the hand's own wrist→knuckle size means the gesture
  works the same whether your hand is close to or far from the camera.
- `Studio` is a small state machine: it tracks which shape (if any) each
  hand ("Left"/"Right") is currently holding, and handles the transition
  into/out of two-hand resize+rotate mode by recording a "baseline"
  (starting distance, angle, size, rotation) the moment both hands grab
  the same shape.
- `Shape.draw()` renders circles, squares, and triangles as filled polygons
  so rotation is just a matter of changing the angle passed into
  `_rotated_poly()`.

## Ideas for extending it further

- Add more shape types (star, hexagon) — just extend `SHAPE_TYPES` and
  `Shape.draw()`.
- Add a "pinch and shake" gesture to delete a shape.
- Add shape-to-shape collision so shapes can't overlap.
- Save/load a canvas of shapes to JSON.
- Two-hand gesture to snap a shape to a grid.
