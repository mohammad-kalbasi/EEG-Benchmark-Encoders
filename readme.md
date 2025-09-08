# EEG2025 Challenge – Temporal Encoding Strategies

This repository contains our work for the [EEG-BCI Challenge 2025](https://eeg2025.github.io/).  
The main focus of this study is to implement and compare different **temporal encoding strategies** for EEG decoding.  

## Overview

Our approach is structured around three key stages:

1. **Per-Channel Encoding & Pre-training**  
   - We design and evaluate different strategies for encoding EEG signals at the channel level.  
   - Pre-training is performed to build strong per-channel and overall representations.  

2. **Temporal + Channel Modeling with LaBraM**  
   - After temporal structure extraction, we employ the **LaBraM Transformer** to capture both temporal and channel-wise attention.  
   - The LaBraM backbone is adapted to support multiple encoder designs.  

3. **Self-Supervised Objectives**  
   - We experiment with two self-supervised pre-training paradigms:  
     - **Reconstruction-based pre-training** (end-to-end masked autoencoder).  
     - **VQ-VAE logit prediction** (quantized latent prediction).  
   - Finally, the pre-trained models are fine-tuned on the challenge tasks.  

## To-Do List

- [ ] Implement VQ-VAE based prediction structure  
- [ ] Implement end-to-end masked autoencoder  
- [ ] Modify LaBraM to support diverse encoder structures  
- [ ] Train BioFAME Encoder  
- [ ] Train our proposed Encoder  
- [ ] Fine-tune on challenge tasks  

## Dataset

Due to hardware limitations, we currently use only **Release 5** of the [EEG2025 dataset](https://eeg2025.github.io/data/).  
In future work, we plan to scale training to all releases for more comprehensive benchmarking.  

## Acknowledgements

This repository builds heavily upon the following open-source implementations:

- [EEG2025 official repository](https://github.com/eeg2025)  
- [Apple ML-FAME](https://github.com/apple/ml-famae)  
- [LaBraM](https://github.com/935963004/LaBraM)  

We gratefully acknowledge these contributions.  

## Future Plans

Beyond the current implementations, we plan to extend this repository into a **general benchmark framework** for EEG temporal encoding strategies. This will involve integrating additional well-known encoder architectures to provide a broad comparison platform.  
