# Project: Automated Brain Tumor Classification using Deep Learning

This project explores the application of deep learning models for the automated classification of brain tumors from MRI scans. The goal is to improve diagnostic accuracy and efficiency compared to manual interpretation.

[cite_start]The models classify MRI scans into one of four categories: **glioma, meningioma, pituitary tumor, or no tumor**[cite: 92].

---

### Key Features & Results

Three different architectures were developed and evaluated to tackle this classification challenge:

1.  **Fine-tuned ResNet-50:** Leveraged transfer learning to adapt a pre-trained ResNet-50 model. This approach yielded the best performance.
    * [cite_start]**Accuracy: 99%** [cite: 194]

2.  **Vision Transformer (ViT):** A transformer-based architecture using patch-based attention mechanisms.
    * [cite_start]**Accuracy: 98%** [cite: 196]

3.  **Fully Connected Network:** A baseline model that highlighted the limitations of non-spatial architectures.
    * [cite_start]**Accuracy: 87%** [cite: 198]

#### Model Performance

The confusion matrix below shows the performance of a high-performing Vision Transformer model, correctly classifying the vast majority of test images.

![Confusion Matrix for the Vision Transformer Model](visuals/confusion_matrix.png)

---

### Tech Stack

* [cite_start]**Frameworks & Libraries:** PyTorch, Scikit-learn, NumPy, OpenCV [cite: 136, 128, 191]
* [cite_start]**Models:** ResNet-50, Vision Transformer (ViT), Custom CNN, Fully Connected Network [cite: 93]
* [cite_start]**Techniques:** Transfer Learning, Data Augmentation, Batch Normalization, Dropout, Early Stopping [cite: 178, 185]

---

### Dataset

This project uses the **Brain Tumor MRI Dataset** available on Kaggle. [cite_start]The dataset contains 2D MRI scans in JPEG format across the four classification categories[cite: 102, 294].

**You must download the dataset from the link below and place it in a folder named `data/` inside this project directory.**

* **Dataset Source:** [https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset)

---

### How to Run

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/YourUsername/Projects.git](https://github.com/YourUsername/Projects.git)
    cd Projects/Project_Brain_Tumor_Classification
    ```
2.  **Set Up the Dataset:**
    * Download the dataset from the [Kaggle source](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset).
    * You will have a `BTMRI.zip` file.
    * Unzip the file. This will create two folders: `Testing` and `Training`.
    * Place both the `Testing` and `Training` folders inside this project directory.

3.  **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
4.  **Run the Script:**
    ```bash
    python src/main.py
    ```