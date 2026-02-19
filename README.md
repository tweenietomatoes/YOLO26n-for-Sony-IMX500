# YOLO26n for Sony IMX500

YOLO26n object detection model, quantized and post-processed for the Raspberry Pi AI Camera (IMX500) NPU.

| | |
|---|---|
| File | `imx500_network_yolo26n_pp.rpk` |
| Task | Object detection |
| Input | 640x640 RGB |
| Classes | 80 (COCO 2017) |
| Output | Post-processed: boxes (300,4), scores (300,), classes (300,), num_dets (1,) |
| On-chip NMS | Yes (`MultiClassNMSWithIndices`) — no CPU-side NMS needed |
| Inference | ~7.6 FPS on Raspberry Pi 5 |
| Chip Memory | 7.16 / 8.00 MB (90% utilization) |
| Model Size | 2.68 MB (RPK 3.2 MB) |
| Converter | sdspconv 3.17.1 |
| Packager | imx500-tools (Raspberry Pi) |
| SHA-256 | `d74a36bb6b54a2ff177bc7fd1d2d6bbff33819558bfe55b91aeb427fb202b214` |

## Output Tensor Format

The `_pp` (post-processed) model runs NMS on the NPU via `MultiClassNMSWithIndices`. Outputs are already deduplicated — **do not apply CPU-side NMS**.

```
boxes, scores, classes, num_dets = imx500.get_outputs(metadata)
```

| Tensor | Shape | Format | Description |
|--------|-------|--------|-------------|
| `boxes` | (300, 4) | `[x1, y1, x2, y2]` | Bounding boxes in 640x640 pixel coords |
| `scores` | (300,) | float 0-1 | Confidence scores (8-bit, 1/256 resolution) |
| `classes` | (300,) | int 0-79 | COCO class indices |
| `num_dets` | (1,) | int | Number of valid detections (rest is padding) |

To scale boxes to your image, use simple stretch scaling:

```python
h, w = frame.shape[:2]
sx, sy = w / 640, h / 640
x1, y1, x2, y2 = boxes[i]
px1, py1, px2, py2 = int(x1 * sx), int(y1 * sy), int(x2 * sx), int(y2 * sy)
```

## Quick Start

### Install

```bash
sudo cp imx500_network_yolo26n_pp.rpk /usr/share/imx500-models/
sha256sum -c imx500_network_yolo26n_pp.rpk.sha256
```

### Run inference

```python
from picamera2 import Picamera2
from picamera2.devices import IMX500

imx500 = IMX500("/usr/share/imx500-models/imx500_network_yolo26n_pp.rpk")
picam2 = Picamera2(imx500.camera_num)
config = picam2.create_preview_configuration(buffer_count=12)
picam2.configure(config)
picam2.start()

while True:
    metadata = picam2.capture_metadata()
    outputs = imx500.get_outputs(metadata)
    if outputs is None:
        continue

    boxes, scores, classes, num_dets = outputs
    n = int(num_dets[0])

    for i in range(n):
        if scores[i] >= 0.30:
            x1, y1, x2, y2 = boxes[i]
            print(f"class={int(classes[i])} conf={scores[i]:.2f} box=[{x1:.0f},{y1:.0f},{x2:.0f},{y2:.0f}]")
```

Key points:
- Use `create_preview_configuration` (not `create_still_configuration`) for continuous inference
- `buffer_count=12` ensures the sensor-NPU-CPU pipeline runs smoothly
- No `nms()` call needed — the NPU already performs NMS on-chip

## Repository Structure

```
.
├── imx500_network_yolo26n_pp.rpk          # Deploy-ready RPK for AI Camera
├── imx500_network_yolo26n_pp.rpk.sha256   # SHA-256 checksum
├── yolo26n_imx_model/                     # Converter pipeline artifacts
│   ├── yolo26n_imx.onnx                   # Quantized ONNX model
│   ├── packerOut.zip                      # Converter output package
│   ├── dnnParams.xml                      # Network parameters & tensor layout
│   ├── labels.txt                         # 80 COCO class labels
│   ├── yolo26n_imx_MemoryReport.json      # Chip memory report
│   └── yolo26n_imx.pbtxt                  # Protobuf graph definition
├── LICENSE
└── README.md
```

## Rebuild RPK

To repackage with a different `imx500-tools` version:

```bash
imx500-package -i yolo26n_imx_model/packerOut.zip -o output/
```

## Requirements

- Raspberry Pi 5 + AI Camera (IMX500)
- Raspberry Pi OS
- `picamera2`, `imx500-firmware`, `imx500-models`

## License

AGPL-3.0
