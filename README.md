# YOLO26n — IMX500

YOLO26n object detection, post-processed for the Raspberry Pi AI Camera NPU.

| | |
|---|---|
| File | `imx500_network_yolo26n_pp.rpk` |
| Task | Object detection |
| Input | 640×640 |
| Dataset | COCO 2017 (coco.yaml, fraction=0.2) |
| Output | PP — boxes (300,4) scores (300,) classes (300,) num_dets (1,) |

## Install

```bash
sudo cp imx500_network_yolo26n_pp.rpk /usr/share/imx500-models/
```
## Example
```bash

from picamera2 import Picamera2
from picamera2.devices import IMX500
from picamera2.devices.imx500.postprocess import nms

imx500 = IMX500("/usr/share/imx500-models/imx500_network_yolo26n_pp.rpk")
picam2 = Picamera2(imx500.camera_num)
picam2.start()

while True:
    metadata = picam2.capture_metadata()
    outputs = imx500.get_outputs(metadata)
    if outputs is None:
        continue
    boxes, scores, classes, num_dets = outputs
    n = int(num_dets[0])
    keep = nms(boxes[:n], scores[:n], iou_thres=0.45)
    for i in keep:
        print(f"class={int(classes[i])} conf={scores[i]:.2f} box={boxes[i]}")
```        
## Requirements

 - Raspberry Pi 5 + AI Camera (IMX500)
 - Raspberry Pi OS 
 - picamera2, imx500-firmware

**License**
- AGPL-3.0
