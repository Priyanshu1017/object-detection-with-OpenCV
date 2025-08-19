# object-detection-with-OpenCV

Concise guide to run the example object-detection scripts in this repo (image, video, realtime).

## Quick checklist

- [ ] Activate or create a virtual environment
- [ ] Install dependencies from `requirements.txt`
- [ ] Ensure model files exist (YOLO and MobileNetSSD)
- [ ] Run with `main.py` or run individual scripts directly

## Setup (Windows PowerShell)

From the project root:

```powershell
# create venv (only if you don't already have one)
python -m venv .venv

# activate the venv (PowerShell)
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks scripts, run (as administrator) once:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

## Install dependencies

With the venv activated:

```powershell
pip install -r requirements.txt
```

requirements.txt includes: opencv-python, numpy, imutils

## Required model files

- YOLO (for `detection-using-image` and `detection-using-video`): place these files in `yolo-coco/`:
  - `coco.names` (class labels)
  - `yolov3.cfg` (network config)
  - `yolov3.weights` (weights — ~200+ MB). Download from: https://pjreddie.com/media/files/yolov3.weights

- MobileNetSSD (for `real-time-object-detection`): already present in `real-time-object-detection/` as
  `MobileNetSSD_deploy.caffemodel` and `MobileNetSSD_deploy.prototxt.txt`.

If any model file is missing the script will error; download and place the files accordingly.

## Run examples (using launcher)

`main.py` at repository root can run any example and forwards flags to the underlying scripts. Examples:

```powershell
# show available modes
python main.py --mode list

# run the image (YOLO) example
python main.py --mode image --image detection-using-image/images/baggage_claim.jpg

# run the video (YOLO) example
python main.py --mode video --input detection-using-video/videos/airport.mp4 --output detection-using-video/output/airport_output.avi

# run the realtime webcam example (MobileNetSSD)
python main.py --mode realtime

# preview command without executing
python main.py --mode image --image detection-using-image/images/baggage_claim.jpg --dry-run
```

Notes:
- `main.py` runs scripts with the same Python interpreter you used for `python` — so activate the venv first.

## Run individual scripts directly

- Image (YOLO):

```powershell
python detection-using-image/yolo.py --image <path/to/image> [--confidence 0.5] [--threshold 0.3]
```

- Video (YOLO):

```powershell
python detection-using-video/yolo_video.py --input <in.mp4> --output <out.avi> --yolo yolo-coco [--confidence 0.5] [--threshold 0.3]
```

- Realtime (MobileNetSSD):

```powershell
python real-time-object-detection/real_time_object_detection.py
```

## Troubleshooting

- "module cv2 not found": make sure `opencv-python` is installed in the active venv (`pip show opencv-python`).
- File/path errors for YOLO files: run scripts from project root or pass absolute paths (e.g. `--yolo C:\path\to\yolo-coco`).
- If `main.py` errors when running a script, copy the printed command (use `--dry-run`) and run it directly to see full error output.

## Adding or freezing dependencies

To update `requirements.txt` after adding packages:

```powershell
pip freeze > requirements.txt
```

## License

Provided for learning and experimentation.
# object-detection-with-OpenCV
detection of objects in real time, image and from videos
