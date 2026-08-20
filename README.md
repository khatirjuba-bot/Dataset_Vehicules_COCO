# Vehicle Detection Dataset (COCO 1.0)

A Computer Vision dataset created for vehicle bounding box detection, formatted according to the COCO 1.0 specification using CVAT.

## Project Structure
- `annotations/`: Contains `instances_default.json` with standard COCO annotations.
- `images/`: Original source images used for bounding box annotations.

## Annotation Details
- **Tool:** CVAT (Computer Vision Annotation Tool)
- **Format:** COCO 1.0 JSON
- **Classes:** Vehicle (Car)
- **Quality Control:** Precise 2D bounding boxes avoiding background noise.

## Usage
Suitable for training or fine-tuning Computer Vision models (e.g., YOLO, Faster R-CNN) for vehicle detection tasks
