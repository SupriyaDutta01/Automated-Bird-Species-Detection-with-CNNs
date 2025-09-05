# 🐦 Automated Bird Species Detection

This project focuses on **automated bird species classification** using deep learning models on the **CUB-200-2011 dataset**.  
The dataset contains **200 bird species** with over **11,000 images**, making it a standard benchmark for fine-grained image classification.

---

## 📂 Dataset
- **Name**: [CUB-200-2011 (Caltech-UCSD Birds)](http://www.vision.caltech.edu/datasets/cub_200_2011/)  
- **Classes**: 200 bird species  
- **Images**: ~11,788 (train/test split provided)  

---

## ⚙️ Methods
1. **Data Preprocessing**
   - Resizing, normalization, augmentation (`torchvision.transforms`)
   - Train/Test split using official dataset annotations  

2. **Model Training**
   - Multiple deep learning architectures tested:
     - **ResNet18** (CNN baseline, fine-tuned)
     - **EfficientNet-B0** (lightweight CNN)
     - **Swin Transformer** (`swin-tiny-patch4-window7-224`)
     - **Vision Transformer (ViT)**  
   - Loss Function: **CrossEntropyLoss**  
   - Optimizer: **Adam / AdamW**  
   - Mixed Precision Training: **torch.cuda.amp**  

3. **Evaluation**
   - Metric: **Accuracy (%)** on test set  

---

## 🤖 Models and Performance
| Model             | Type               | Observations |
|-------------------|--------------------|--------------|
| **ResNet18**      | CNN (Baseline)     | Tends to **underfit**, limited capacity for fine-grained details |
| **EfficientNet-B0** | CNN (Lightweight) | Balanced performance, sometimes **underfits** due to small size |
| **Swin Transformer** | Transformer       | **Best fit** – captures fine-grained details, strong performance |
| **Vision Transformer (ViT)** | Transformer | May **overfit** on limited data, but strong accuracy with augmentations |

---

## 📚 Libraries Used
- **Deep Learning**: PyTorch, Torchvision, Hugging Face Transformers, timm  
- **Data Handling**: Pandas, NumPy  
- **Visualization**: Matplotlib, Seaborn  
- **Utilities**: OpenCV, PIL, tqdm  

---

