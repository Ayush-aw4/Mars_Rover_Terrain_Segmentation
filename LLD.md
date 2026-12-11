# Low-Level Design (LLD) — Mars Rover Terrain Segmentation

## 1. Components
| Component | Responsibility |
|---|---|
| Dataset loader | Read AI4Mars images and masks |
| Data validator | Check image/mask pairing, dimensions and label values |
| Mask processor | Apply ignore regions and map labels to model class IDs |
| Split manager | Create train/validation partitions and preserve expert test sets |
| Transform pipeline | Resize and normalize images; resize masks with label-safe interpolation |
| Dataset class | Return image tensor and target mask |
| DataLoaders | Batch and shuffle training data |
| Model factory | Construct DeepLabV3+ with ResNet-50 encoder and four output classes |
| Loss | Compute class-weighted cross-entropy while ignoring unlabeled pixels |
| Trainer | Forward pass, backward pass, optimizer and mixed precision |
| Evaluator | Compute per-class IoU, mIoU and pixel accuracy |
| Inference API | Load checkpoint and predict terrain masks |
| React client | Upload/display an image and visualize predicted segmentation |

## 2. Label Contract
The model predicts four semantic classes:
- Soil
- Bedrock
- Sand
- Big Rock

The data pipeline must maintain a single documented mapping between raw dataset values and model class IDs. The resume reports raw mask values `[0, 1, 3, 255]` in project work; verify the exact mapping in the preprocessing code. The value used for unlabeled/ignored pixels must be excluded from the loss and metrics.

## 3. Preprocessing Rules
- Validate that every image has the intended mask.
- Apply rover-body and >30 m exclusion rules consistently.
- Resize images using image-appropriate interpolation.
- Resize masks using nearest-neighbor interpolation to avoid inventing class IDs.
- Normalize images using the same statistics at training and inference.
- Keep expert test sets out of model selection and training.

## 4. Training Flow
1. Load a batch of images and masks.
2. Move tensors to the selected device.
3. Run model forward pass.
4. Calculate weighted cross-entropy, excluding ignored pixels.
5. Clear gradients, backpropagate and update optimizer.
6. Use mixed precision only where supported and validated.
7. Save latest training state and best model according to a documented validation criterion.
8. Evaluate the final selected checkpoint on each expert test set.

## 5. Metrics
For each class:
`IoU = intersection / (union + epsilon)`

`mIoU = mean(class IoU values)`

Pixel accuracy:
`correct valid pixels / total valid pixels`

Document whether absent classes are excluded or assigned a value in mIoU. Apply the same ignore mask to all metrics.

## 6. Inference Contract
Document the actual API contract in the backend:
- Request: image file and accepted formats/size limits.
- Response: predicted mask, class labels, and optionally visualization/metrics.
- Errors: unsupported file, corrupt image, oversized upload, missing model checkpoint.

Do not invent endpoint names; copy the real routes from the FastAPI application.

## 7. Test Plan
- Dataset integrity and image/mask alignment.
- Valid label IDs after preprocessing.
- Ignore-label pixels excluded from loss and metrics.
- Output shape equals expected batch/classes/spatial dimensions.
- Metric unit tests on small known masks.
- Checkpoint load and single-image inference smoke test.
- API tests for valid and invalid uploads.
- Frontend test for loading, success and error states.

## 8. Reproducibility
Record dataset version, split seed, image size, batch size, class weights, optimizer, learning rate, epochs, augmentation, checkpoint-selection rule and package versions. The resume confirms 3 epochs, FP16 and a Colab T4 for the reported run; fill remaining settings from the training notebook.
