# Product Requirements Document (PRD) — Mars Rover Terrain Segmentation

## 1. Product Summary
A computer-vision application that takes a Mars rover image and produces a pixel-level terrain segmentation for soil, bedrock, sand and big rock.

## 2. Problem
Visual interpretation of rover imagery is important for understanding terrain. Manually identifying terrain regions is time-consuming; semantic segmentation can provide a consistent first-pass annotation.

## 3. Target Users
- Students and researchers exploring planetary computer vision.
- Developers evaluating semantic-segmentation models.
- Demonstration users who want to upload a rover image and inspect predicted terrain regions.

## 4. User Stories
- As a user, I can submit a supported rover image.
- As a user, I can see a color-coded segmentation result.
- As a user, I can identify which terrain classes were detected.
- As a developer, I can reproduce training and evaluation.
- As a reviewer, I can inspect class-wise metrics and known model limitations.

## 5. Functional Requirements
1. Load and preprocess AI4Mars imagery and masks.
2. Exclude invalid/unlabelled regions correctly.
3. Train a four-class segmentation model.
4. Evaluate against a baseline and expert-labeled test sets.
5. Report per-class IoU, mIoU and pixel accuracy.
6. Serve inference through FastAPI.
7. Provide a React interface for image submission and result display.
8. Handle invalid uploads and model-loading failures clearly.

## 6. Non-Functional Requirements
- Reproducible data splits and training configuration.
- Consistent preprocessing between training and inference.
- Evaluation that avoids test-set leakage.
- Inference errors should be understandable.
- Results must disclose class imbalance and weaker class performance.

## 7. Acceptance Criteria
- A documented training pipeline runs on the specified dataset.
- The model outputs four terrain classes at pixel level.
- Validation and expert-test metrics can be reproduced.
- API returns a prediction for a valid image.
- UI displays the original image and segmentation result.
- README documents setup, model download/checkpoint placement and limitations.

## 8. Reported Benchmark
The reported run achieved 79.75% validation mIoU, 78.51% mIoU and 95.95% pixel accuracy on test_min3, and 64.50% mIoU on test_min1. Big Rock IoU was 37.8% on test_min3. Treat these as experiment results, not guaranteed product performance.

## 9. Out of Scope
- Autonomous rover navigation or control.
- Safety-critical terrain decisions.
- Claims of generalization to all Mars locations or imaging conditions.

## 10. Release Checklist
- [ ] Dataset source, access and license notes
- [ ] Label mapping and ignore-region documentation
- [ ] Training/evaluation instructions
- [ ] Model checkpoint instructions (avoid committing large files without considering Git LFS/releases)
- [ ] FastAPI route documentation
- [ ] React setup and screenshots
- [ ] Example predictions and limitations
