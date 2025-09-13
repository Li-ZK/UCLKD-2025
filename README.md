This is a code demo for the paper "Hyperspectral Target Detection Based on Unsupervised Contrastive Learning and Spatial-Spectral Knowledge Distillation". IEEE Geoscience and Remote Sensing Letters, 22, 1-5. doi:10.1109/LGRS.2025.3566955.

[1] F. Mo, Z. Li, X. Gong, C. Wang and B. Yuan, "Hyperspectral Target Detection Based on Unsupervised Contrastive Learning and Spatial–Spectral Knowledge Distillation," in IEEE Geoscience and Remote Sensing Letters, vol. 22, pp. 1-5, 2025, Art no. 5504605, doi: 10.1109/LGRS.2025.3566955. 

## Requirements
CUDA = 11.3

python = 3.9.18

torch = 1.11.0+cu113

scikit-learn==1.6.1

numpy = 1.26.0

## Usage:
1. You can directly test the model on abu-beach-3.

2. If you want to train on another dataset, please change the "TrainOrNot" status to "True" and modify parameters such as the data path accordingly.

3. Before using the code, please visit the Hugging Face website to download the model weights for HyperSIGMA. The link is as follows: https://huggingface.co/WHU-Sigma/HyperSIGMA/tree/main. And download the model weights named
    - `spat-vit-base-ultra-checkpoint-1599.pth`
    - `spec-vit-base-ultra-checkpoint-1599.pth`

    and save them to the directory: `./pth`


















