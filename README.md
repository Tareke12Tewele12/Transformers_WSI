## Quickstart

1. **Clone the repository**

```bash
git clone https://github.com/jaketae/vit-breast-cancer.git
cd vit-breast-cancer
```

2. **Set up a Python virtual environment and install dependencies**

```bash
python -m venv venv
source venv/bin/activate   # On Windows use `venv\Scripts\activate`
pip install -r requirements.txt
```

3. **Training and Evaluation**

* To train a model:

```bash
python train.py
```

* To evaluate a model checkpoint:

```bash
CUDA_VISIBLE_DEVICES=1 python evaluate.py --device cuda --checkpoint checkpoints/vit_freeze
```

Use the appropriate flags as needed.

---

## Dataset

This project uses the **Breast Histopathology Images** dataset. You can download it directly from the website or via Kaggle's Python API:

```bash
kaggle datasets download paultimothymooney/breast-histopathology-images
```

After downloading, create a subfolder (e.g., `raw`) and unzip the dataset into it:

```bash
unzip breast-histopathology-images.zip -d raw
```

Refer to the [Kaggle API documentation](https://www.kaggle.com/docs/api) for more details.

---

## Training Options

To view all supported arguments for training, run:

```bash
python train.py -h
```

**Example arguments include:**

* `--name`: experiment name
* `--device`: device to use (CPU or CUDA)
* `--log_path`: path for logging
* `--data_path`: dataset location
* `--save_path`: checkpoint save location
* `--model`: model architecture
* `--freeze`: layers to freeze
* `--epochs`: number of training epochs
* `--lr`: learning rate
* `--classifier_lr`: learning rate for classifier
* `--split`: train/validation split
* `--threshold`: classification threshold
* `--batch_size`: batch size
* `--num_workers`: number of data loader workers

