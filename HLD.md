# High-Level Design (HLD) — Mars Rover Terrain Segmentation

## 1. Overview
A semantic-segmentation system that labels pixels in Mars rover imagery as soil, bedrock, sand or big rock. The project uses NASA JPL's AI4Mars dataset and a PyTorch DeepLabV3+ model with a ResNet-50 encoder.

## 2. Goals
- Train a pixel-wise terrain classifier.
- Evaluate against an all-soil baseline and expert-labeled test data.
- Analyze class-level performance, especially the difficult Big Rock class.
- Provide inference through a FastAPI backend and React frontend.

## 3. System Architecture
```text
AI4Mars images + masks
        |
        v
Dataset inspection and filtering
        |
        v
Mask cleanup / ignore-label handling
        |
        v
Train / validation split + held-out expert test sets
        |
        v
Image and mask preprocessing
        |
        v
PyTorch Dataset / DataLoader
        |
        v
DeepLabV3+ (ResNet-50 encoder)
        |
        v
Pixel-wise logits -> class predictions
        |
        v
IoU / mIoU / pixel accuracy / class analysis
        |
        v
Saved model -> FastAPI inference -> React UI
```

## 4. Dataset and Preparation
- Dataset: AI4Mars, NASA JPL.
- Reported source data: 18,130 images; 16,064 retained labelled images.
- Training/validation split: 14,457 / 1,607.
- Two expert test sets of 322 images each were held out.
- Rover-body and pixels beyond 30 m were masked.
- Unlabelled pixels should be treated as ignore labels, not as a terrain class.

## 5. Model and Training
- DeepLabV3+ with ResNet-50 encoder.
- Approximately 26.7 million parameters.
- Class-weighted cross-entropy.
- Three training epochs in the reported Colab T4 experiment, using FP16 mixed precision.

## 6. Reported Evaluation
- Validation mIoU: 79.75%.
- Expert test_min3 mIoU: 78.51%; pixel accuracy: 95.95%.
- Expert test_min1 mIoU: 64.50%.
- Test_min3 Big Rock IoU: 37.8%, indicating a major weakness.
- Compare results with the all-soil baseline and report each class separately.

## 7. Serving Architecture
- FastAPI exposes image-inference functionality.
- React provides the user interface.
- The exact endpoint paths, request schema, response schema and hosting setup must be documented from the implementation.

## 8. Risks
- Class imbalance and weak Big Rock performance.
- Domain shift between training labels and expert test images.
- Resizing can affect small terrain features.
- Incorrect ignore-mask handling can distort loss and metrics.
- Large model checkpoint size can affect deployment and cold-start time.
