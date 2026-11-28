# Sketch to Level: Hand-Drawn Maps to Playable Unity Levels

Draw a dungeon layout on paper, photograph it, and walk around it in Unity.

This project connects a small computer vision pipeline (Python, PyTorch, OpenCV) to a Unity loader (C#). A scanned sketch of rooms and corridors is cleaned up, segmented by a U-Net, exported as a JSON grid, and rebuilt in Unity as a level with colliders and a controllable player.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BAKER-2/AI-Based-2D-Level-Generation/blob/main/notebooks/ai_level_generation.ipynb)

![Binarized sketch and the U-Net output, and the Unity level built from it](assets/pipeline.png)

<sub>The Unity screenshot and demo come from the original run, when the loader placed tiles upside down (image rows count downward, Unity's y-axis points up). That's fixed in `MapLoader.cs`, so new runs keep the sketch's orientation.</sub>

### Demo

https://github.com/user-attachments/assets/0a715a80-6373-41c2-b364-2b53d0ff5279

## How it works

1. **Synthetic training data.** 500 random 128×128 layouts: non-overlapping rectangular rooms connected by L-shaped corridors along a nearest-neighbour spanning tree, so every room is reachable. Split 400 train / 100 validation.
2. **Segmentation model.** A U-Net (four down/up levels, 64 to 1,024 channels) trained in PyTorch with binary cross-entropy, Adam (lr 1e-3), batch size 16, for 10 epochs.
3. **Sketch preprocessing.** The photo is converted to grayscale, binarized with Otsu thresholding and resized to 128×128.
4. **Export.** The predicted mask is turned into a list of open floor cells and saved as JSON (`data/levels/final_level.json`).
5. **Unity reconstruction.** `MapLoader.cs` reads the JSON with MiniJSON and places a 1×1 wall prefab on every cell that is not floor. `PlayerController.cs` (Rigidbody2D movement) and `CameraFollow.cs` make it playable.

## Results

- The final sketch produced **6,600 floor cells** on a 128×128 grid. Unity filled the remaining **9,784 cells** with wall tiles, and the demo shows a player moving through the rebuilt level.
- The U-Net output is cleaner than the raw threshold: stray specks from pen texture and paper are removed, and wall edges are straightened (compare the two images above).
- It took several iterations to get there. Early versions produced fragmented masks that did not resemble the drawing:

![Early attempts compared with the final output](assets/iterations.png)

## Limitations and next steps

I'm listing these openly because they decide what the results above can and can't claim.

- **Training data is too clean.** The model is trained on clean synthetic masks, with the input image identical to the target. It learns to tidy up shapes, but it never sees sketch-like noise during training. Next step: generate sketch-style inputs (blur, uneven line thickness, pen texture, slight rotation) paired with the clean masks.
- **No labelled test set yet.** Because there are no hand-labelled ground-truth masks for real sketches, I don't report IoU or accuracy figures. Next step: label 5 to 10 real sketches and compare the U-Net against a plain Otsu baseline on IoU, precision and recall.
- **Rectilinear layouts only.** Curved walls and round rooms are outside the training distribution.
- **One GameObject per tile.** Fine for a 128×128 grid, but a Unity Tilemap would scale better for bigger levels.

## Run it yourself

**Python (Google Colab recommended)**
1. Open the notebook with the badge above. A GPU runtime makes training much faster.
2. Run the cells top to bottom. In section 4, set `HANDDRAWN_PATH` to your own sketch.
3. The notebook writes `handdrawn_extracted_map.json`.

To run locally instead: `pip install -r requirements.txt`, then drop the Google Colab cells (`drive.mount`).

**Unity**
1. Create a 2D project (Built-in Render Pipeline).
2. Copy `unity/Scripts/` into `Assets/`, and add [MiniJSON](https://gist.github.com/darktable/1411710) (MIT) as `Assets/MiniJSON.cs`.
3. Make a 1×1 wall sprite prefab with a `BoxCollider2D`.
4. Add an empty GameObject with `MapLoader`, assign the JSON file and the wall prefab.
5. Add a player sprite with `Rigidbody2D` (gravity scale 0), a collider and `PlayerController`, and put `CameraFollow` on the main camera. Press Play.

## Project structure

```
├── notebooks/ai_level_generation.ipynb   data generation, training, inference, JSON export
├── unity/Scripts/                        MapLoader, PlayerController, CameraFollow (C#)
├── data/levels/                          final level JSON and two early attempts
├── assets/                               images used in this README
├── requirements.txt
└── LICENSE
```

## Tech stack

Python · PyTorch · OpenCV · NumPy · Albumentations · Google Colab · Unity · C#

## Credits

Built by Baker Huseyin and Islah Haoues as the term project for Advanced Computer Vision (CMP5205). U-Net architecture from Ronneberger et al., 2015. JSON parsing with MiniJSON (MIT).

Released under the [MIT License](LICENSE).
