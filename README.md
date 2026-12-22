# Image Segmentation with CamVid Dataset 🚗🛣️

A hands-on learning project focused on understanding and implementing **Semantic Image Segmentation** using the **CamVid (Cambridge-driving Labeled Video Database)** dataset. 

## 📌 Project Overview
The goal of this project is to build a foundational understanding of computer vision segmentation workflows—from inspecting raw images and pixel-level masks to training and evaluating a deep learning model.

## 📂 Dataset Structure
The project uses the CamVid dataset organized into six directories:
- `train/` & `train_labels/`: Training images and their corresponding segmentation masks.
- `val/` & `val_labels/`: Validation images and masks for tuning the model.
- `test/` & `test_labels/`: Unseen images and masks for final evaluation.

## 🛠️ Current Progress & Features
- [x] Dataset directory exploration and file count verification.
- [x] Automated corrupted image and mask integrity checks using `PIL`.
- [ ] Image and mask visualization.
- [ ] Data preprocessing and pipeline setup (resizing, normalization, mask encoding).
- [ ] Model training (e.g., U-Net) and evaluation.

## 💻 Tech Stack
- **Language:** Python
- **Environment:** Google Colab
- **Libraries:** `os`, `Pillow (PIL)`, `NumPy`, `Matplotlib`, `PyTorch` / `TensorFlow` *(update as you go)*

## 🚀 Getting Started
1. Clone the repository:
   ```bash
   git clone https://github.com
   ```
2. Open the notebook in **Google Colab** and mount/download the CamVid dataset to `/content/dataset/CamVid`.
3. Run the verification cells to ensure all images and labels are intact before training.

