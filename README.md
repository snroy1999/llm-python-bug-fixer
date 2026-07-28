# LLM Python Bug Fixer

Fine-tuned a Large Language Model (LLM) using LoRA (Low-Rank Adaptation) to automatically identify and fix buggy Python code. This project demonstrates an end-to-end LLM fine-tuning workflow using the Hugging Face ecosystem, covering dataset preparation, training, evaluation, and model deployment.

---

## Project Overview

This project fine-tunes **Qwen2.5-0.5B-Instruct** on the **PyResBugs** dataset to learn how to transform faulty Python implementations into corrected code.

The complete workflow includes:

- Dataset preprocessing
- Prompt formatting
- LoRA fine-tuning
- Model evaluation
- Saving the LoRA adapter
- Merging the adapter with the base model
- Inference on unseen examples

---

## Features

- Fine-tuned Qwen2.5-0.5B-Instruct using LoRA
- Parameter-efficient fine-tuning
- Custom prompt engineering
- Training optimized for a 4 GB GPU
- Automatic Python bug fixing
- Saved LoRA adapter and merged model
- End-to-end reproducible notebook

---

## Model

| Component | Value |
|----------|-------|
| Base Model | Qwen2.5-0.5B-Instruct |
| Fine-Tuning Method | LoRA |
| Framework | Hugging Face Transformers |
| Trainer | TRL SFTTrainer |
| Precision | FP16 |

---

## Dataset

**Dataset:** PyResBugs

The dataset contains pairs of:

- Implementation-Level Description
- Faulty Python Code
- Correct Python Code

The model learns to generate corrected implementations from buggy code examples.

---

## Training Configuration

| Parameter | Value |
|----------|-------|
| Epochs | 1 |
| Batch Size | 1 |
| Gradient Accumulation | 2 |
| Learning Rate | 2e-4 |
| Maximum Sequence Length | 256 |
| Training Samples | 1200 |
| GPU | NVIDIA GTX 1650 (4 GB) |

---

## Results

- Successfully completed LoRA fine-tuning
- Training completed in approximately 33 minutes
- Saved the trained LoRA adapter
- Successfully merged the adapter into the base model
- Generated corrected Python code for unseen test examples

---

## Tech Stack

- Python
- PyTorch
- Hugging Face Transformers
- TRL
- PEFT (LoRA)
- Hugging Face Datasets
- Jupyter Notebook
- Git
- GitHub

---

## Project Structure

```text
llm-python-bug-fixer/
│
├── adapters/
├── dataset/
├── notebooks/
│   └── Fine_Tuning.ipynb
├── screenshots/
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Installation

```bash
git clone https://github.com/snroy1999/llm-python-bug-fixer.git

cd llm-python-bug-fixer

pip install -r requirements.txt
```

---

## Usage

Open the notebook:

```
notebooks/Fine_Tuning.ipynb
```

Run the notebook sequentially to:

1. Load the dataset
2. Preprocess and format the data
3. Fine-tune the model using LoRA
4. Save the adapter
5. Merge the adapter with the base model
6. Perform inference on unseen Python code

---

## Note

The merged model is not included in this repository because it exceeds GitHub's file size limit. The notebook contains the complete workflow to reproduce the merged model locally.

---

## Future Improvements

- Fine-tune on larger datasets
- Experiment with QLoRA
- Support additional programming languages
- Develop a web interface for interactive code correction
- Evaluate on more benchmark datasets

---

## Author

**Snehal Roy**

Data Analyst | Data Science Enthusiast

GitHub: https://github.com/snroy1999