# Face Detection Model (Build-Time Only)

- **`face_detection_yunet_2023mar.onnx`** (~227 KB): Official OpenCV Zoo YuNet face detector (MIT/Apache-2.0, from `https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet`).
- Used by `build_feed.py` during Monday schedule syncs (and `python build_feed.py --reprocess-photos`) to automatically compute band/artist focal points (`focus: [x, y]` in `data/artists.json`).
- **Not published to the live site**: `tools/build_dist.py` excludes `tools/` completely.
- Manual overrides set via `tools/photo-focus.html` (saved in `data/photo-focus.json`) always take precedence over auto-detected focal points while an artist's Monday asset ID is unchanged.
