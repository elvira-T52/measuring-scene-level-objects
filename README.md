# Object Detection and Scene Classification Models

Research implementation of pre-trained computer vision models for object detection and scene recognition tasks.

**Code Author**: Timothy Elvira  
**Publication First Author**: Lynn VonderHaar

## Publication

This code accompanies the research paper:

**"Measuring the Impact of Scene Level Objects on Object Detection: Towards Quantitative Explanations of Detection Decisions"**

[Full Paper available at FLAIRS](https://journals.flvc.org/FLAIRS/article/download/138922/144099)

## Project Overview

This repository contains two independent computer vision models used for publication research:

1. **Faster R-CNN Object Detection** (COCO 2017)
2. **Places365 Scene Classification**

---

## 1. Faster R-CNN Object Detection (COCO 2017)

### Model Architecture

Pre-trained Faster R-CNN with ResNet-50 backbone and Feature Pyramid Network (FPN):

- **Backbone**: ResNet-50 with FPN for multi-scale feature extraction
- **Region Proposal Network (RPN)**: Generates object proposals
- **Detection Head**: FastRCNN predictor for classification and bounding box regression
- **Pre-trained on**: COCO 2017 dataset (80 object classes)

### Implementation Details

- **Confidence Threshold**: 0.9 (90% confidence for bounding box annotations)
- **Framework**: PyTorch with torchvision
- **Image Processing**: 
  - Normalization: mean=[0.485, 0.456, 0.406], std=[0.229, 0.224, 0.225]
  - Resize: min_size=800, max_size=1333
- **Output**: Annotated images with bounding boxes and class labels

### Key Features

- Automated batch processing of image directories
- Custom `ImageBoundingBoxAnnotater` class for visualization
- Supports 80 COCO object categories (person, car, bicycle, etc.)
- Saves annotated images with color-coded bounding boxes

### Usage

The model processes images through the pipeline:
1. Image preprocessing and normalization
2. Object detection with Faster R-CNN
3. Filtering detections by confidence threshold (>90%)
4. Annotation with bounding boxes and labels
5. Export annotated images to output directory

---

## 2. Places365 Scene Classification

### Model Architecture

Pre-trained scene recognition model based on Places365 dataset:

- **Architecture**: ResNet-based feature extractor
- **Pre-trained on**: Places365 dataset (365 scene categories)
- **Task**: Scene classification (indoor/outdoor environments)

### Scene Categories

Recognizes 365 distinct scene types including:
- Indoor: bedroom, kitchen, office, restaurant, etc.
- Outdoor: beach, forest, highway, mountain, etc.
- Urban: street, building, bridge, etc.

### Implementation Details

- **Framework**: PyTorch with custom Places365 weights
- **Output**: Top-K scene predictions with confidence scores
- **Batch Processing**: Supports directory-level inference

### Key Features

- Scene-level understanding of images
- Multi-class classification across 365 categories
- Probability distribution over scene types
- Compatible with various image formats

---

## Requirements

### Dependencies
```
torch
torchvision
opencv-python (cv2)
numpy
PIL
```

### Hardware
- GPU recommended for batch processing
- Tested on Google Colab with T4 GPU

## Applications

These models were used in research for:
- Object-level image analysis (Faster R-CNN)
- Scene-level image understanding (Places365)
- Multi-modal visual content analysis
- Automated image annotation pipelines

## Notes

- Both models use transfer learning from large-scale pre-trained weights
- Faster R-CNN provides instance-level object detection
- Places365 provides scene-level contextual understanding
- Models can be used independently or in combination for comprehensive image analysis

## Citation

If you use this code or the methodology in your research, please cite:

```
VonderHaar, L., Elvira, T., et al. "Measuring the Impact of Scene Level Objects on Object Detection: 
Towards Quantitative Explanations of Detection Decisions." 
Proceedings of the Florida Artificial Intelligence Research Society (FLAIRS).
Available at: https://journals.flvc.org/FLAIRS/article/download/138922/144099
```

Original model citations:
- Faster R-CNN: Ren et al., "Faster R-CNN: Towards Real-Time Object Detection with Region Proposal Networks"
- Places365: Zhou et al., "Places: A 10 million Image Database for Scene Recognition"
