# 🩺 Kidney Tumor Segmentation using U-Net

Accurate segmentation of kidney tumors in medical imaging is a critical step in diagnosis and treatment planning.  
This project implements a **U-Net based deep learning model** for semantic segmentation of kidney tumors using medical imaging data.  

The repository was developed as part of a research-focused project to explore **medical image analysis with deep learning**, and demonstrates the application of convolutional neural networks (CNNs) for real-world healthcare challenges.  

## 🚀 Key Features
- Implementation of **U-Net** for kidney tumor segmentation
- Preprocessing pipeline for medical imaging data
- Training and evaluation with visualization of segmentation masks
- Modular and extensible codebase for experimentation

---
## 🏗 Model Architecture (U-Net)

The U-Net model consists of:

Encoder (Contracting Path): Series of convolutional blocks with downsampling to capture context.

Bottleneck: Deepest layer with 1024 feature maps.

Decoder (Expanding Path): Upsampling + skip connections to restore fine details.

Final Output: 1-channel probability map with pixel values between [0, 1].

---
## 🛣️ Highlights:

Uses DoubleConv blocks (Conv → BatchNorm → ReLU → Conv → BatchNorm → ReLU).

---
## 📊 Evaluation Metrics

We evaluate the segmentation using:

⚪Binary Cross-Entropy Loss (BCE Loss)

⚪Dice Coefficient

⚪Intersection over Union (IoU)

⚪Skip connections from encoder to decoder for better localization.

⚪Sigmoid activation at the output for binary segmentation.

---
## 📸 Results :

<p align="center">
  <img src="val_preds.png" alt="Alt text" width="700"/>
</p>

---
## 🔮 Future Work

🔴Train on larger datasets.

🔴Experiment with Attention U-Net and DeepLabv3+.

🔴Use transfer learning from CT-to-US data (as proposed in MICCAI 2021).

---
## 👨‍💻 Author

Abhijith Babu
Passionate ML & AI 🚀

📌 GitHub: [https://github.com/AbhijithBabu12]

📌 LinkedIn: [https://www.linkedin.com/in/abhijith-babu-856170201/]
