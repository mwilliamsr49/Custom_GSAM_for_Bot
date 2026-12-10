# Custom Grounded-SAM for Bot

A custom implementation of **Grounded Segment Anything (Grounded-SAM)** combining Grounding DINO and Segment Anything (SAM) for text-prompted object detection and segmentation.

## Repository Structure

```text
Custom_GSAM_for_Bot/
├── weights/          # Model checkpoints tracked via Git LFS (.pth)
├── outputs/          # Generated segmentation masks, bounding boxes, and annotated images
├── scripts/          # Inference scripts and custom bot integration code
└── README.md
```
*(Update the folder names above if your local directory layout differs.)*

## Prerequisites

- **Python:** 3.8 or higher
- **Hardware:** CUDA-compatible GPU (recommended for real-time inference)
- **Git LFS:** Required to download the 929 MB model weights

## Installation

1. **Install Git LFS** (if not already installed on your machine):
   ```bash
   git lfs install
   ```

2. **Clone the repository and pull the model weights:**
   ```bash
   git clone https://github.com
   cd Custom_GSAM_for_Bot
   git lfs pull
   ```

3. **Create a virtual environment and install dependencies:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use: venv\Scripts\activate

   pip install torch torchvision --index-url https://pytorch.org
   pip install -r requirements.txt
   ```

## Usage

Run inference on an input image using a custom text prompt:

```bash
python inference.py \
  --image_path path/to/input_image.jpg \
  --text_prompt "target object" \
  --output_dir ./outputs
```

*(Replace `inference.py` and the CLI flags above with your exact script name and arguments.)*

### Outputs
Running the pipeline saves the following to the output directory:
- Annotated images with bounding boxes and segmentation overlays
- Raw binary segmentation masks
- Detection metadata (labels and confidence scores)

## Acknowledgments
Built on top of [Grounded-Segment-Anything](https://github.com) by IDEA-Research.
