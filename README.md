# Pattern Room — Fashion-MNIST Garment Classifier

**Pattern Room** is a Convolutional Neural Network (CNN) image classifier and interactive **Streamlit** dashboard built to identify fashion items across the 10 **Fashion-MNIST** categories.

## Overview

The project pairs a Keras/TensorFlow CNN trained on Fashion-MNIST (`cnn.ipynb`) with a self-contained four-section desktop dashboard (`app.py`) featuring real-time image preprocessing, top-3 confidence scoring, model documentation, and developer contact links.

### Key Metrics

| Metric | Value |
| --- | --- |
| Input Size | `28 × 28` grayscale (`[0, 1]` normalized) |
| Output Classes | `10` fashion categories |
| Training / Validation Split | `48,000` train / `12,000` validation (`validation_split=0.2`) |
| Test Set Size | `10,000` images |
| Test Accuracy | `90.77%` |
| Test Loss | `0.2562` |

## Dashboard Sections

- **Home**: Project introduction, quick-start button to the classifier, and headline model metrics.
- **Predict**:
  - Upload a garment image (`PNG`, `JPG`, `JPEG`, or `WEBP`, up to `12 MB` / `16 MP`) or test the built-in **Notebook sample** (ankle boot).
  - Choose background handling (`Automatic`, `Dark`, or `Light`) so light-background images are automatically inverted to match Fashion-MNIST's dark background format.
  - Displays the **top 3 predicted classes** with probability bars and an expandable preview of the exact `28 × 28` grayscale input fed to the CNN.
- **About the model**: Summarizes the dataset split, CNN layers, training configuration, and all 10 learned categories.
- **Contact**: Developer profile and links for **Rahan**.

## Model Architecture & Training

Trained in [cnn.ipynb](cnn.ipynb) using `tensorflow.keras.models.Sequential`:

1. `Conv2D(32, (3, 3), activation="relu", input_shape=(28, 28, 1))`
2. `MaxPooling2D((2, 2))`
3. `Conv2D(64, (3, 3), activation="relu")`
4. `MaxPooling2D((2, 2))`
5. `Flatten()`
6. `Dense(128, activation="relu")`
7. `Dropout(0.3)`
8. `Dense(10, activation="softmax")`

- **Optimizer**: `adam`
- **Loss**: `sparse_categorical_crossentropy`
- **Training**: `10` epochs, batch size `64`, `validation_split=0.2`

### Fashion-MNIST Categories

`T-shirt/top` · `Trouser` · `Pullover` · `Dress` · `Coat` · `Sandal` · `Shirt` · `Sneaker` · `Bag` · `Ankle boot`

## Project Structure

```text
.
├── app.py                    # Self-contained Streamlit web application
├── cnn.ipynb                 # Fashion-MNIST CNN training & evaluation notebook
├── fashion_mnist_model.h5    # Trained Keras CNN model
├── requirements.txt          # Python dependencies
└── README.md                 # Project documentation
```

## Getting Started

### Prerequisites

- Python 3 (verified with Python 3.14.5)
- `pip`

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/rahan1506/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. Create and activate a virtual environment (recommended):

   ```bash
   python -m venv .venv
   # Windows (PowerShell)
   .\.venv\Scripts\Activate.ps1
   # macOS / Linux
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

### Run the App

```bash
python -m streamlit run app.py
```

Ensure `fashion_mnist_model.h5` is in the same directory as `app.py` to enable predictions.

## Usage Notes

- For best accuracy on uploaded images, use isolated garments on a plain background.
- Busy backgrounds or full-outfit photos can lower classification confidence, since the CNN was trained on centered `28 × 28` Fashion-MNIST silhouettes.

## Author

**Rahan**  
Third-year B.Tech AI & Data Science student and aspiring ML engineer.

- **GitHub**: [github.com/rahan1506](https://github.com/rahan1506)
- **LinkedIn**: [linkedin.com/in/rahans](https://www.linkedin.com/in/rahans)
- **Email**: [rahan151006@gmail.com](mailto:rahan151006@gmail.com)
