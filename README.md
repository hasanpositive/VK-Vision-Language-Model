# VK Vision-Language Model 

Vision-Language Model trained on **VK open data** for Russian Visual Question Answering.

## Datasets Used (VK Open Data)
- **GQA-ru**: 27,519 images + 40,000 QA pairs (training)
- **MMBENCH-ru**: 3,910 samples (evaluation)

Source: https://huggingface.co/collections/deepvk/vision-language-modeling

##  Model Architecture
- Encoder: ViT (Vision Transformer)
- Decoder: GPT-2
- Pre-trained: nlpconnect/vit-gpt2-image-captioning

## 📊 Training Results
- Initial Loss: 4.37
- Final Loss: 2.62
- Training Samples: 300
- Epochs: 2

## 📁 Repository Contents
- `vlm_notebook.ipynb` - Complete training code
- `evaluation_results.json` - Test results  
- `project_summary.json` - Project metadata
- `README.md` - This file


## 📥 Download Trained Model
Due to GitHub size limits, the trained model (913 MB) is hosted on Google Drive:

** https://drive.google.com/file/d/1Cv_2G_pP3FQxUJUea32ynjJ65eMWpGAg/view?usp=sharing **


## 🛠️ Technologies Used
- Python 3.12 / PyTorch / Hugging Face Transformers

## 👤 Author
Mohammed Bashiru Hassan Iddrisu

## 📚 Acknowledgments
- VK for open datasets
- Hugging Face for model zoo