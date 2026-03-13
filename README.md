# Multimodal Classification
Implementation of *Early Fusion with Contrastive Learning: A Lightweight Alternative for Multi-modal Classification*. Accepted at LREC 2026

***Please cite our paper in any published work that uses any of these resources.***
~~~
Coming soon
~~~

## Abstract

With the emergence of numerous modalities, such as text, image, audio, etc., the use of effective multimodal systems has increased significantly. However, one of the significant challenges faced by such multimodal systems is effectively aligning and integrating diverse modalities. Several models have been proposed to address these issues; however, state-of-the-art performance is achieved by complex, heavyweight models (complexity measured in terms of trainable parameters) alone. Hence, we propose a simple yet effective lightweight framework explicitly designed for multimodal classification tasks, utilising the early fusion method combined with a contrastive learning approach. The early fusion method focuses on fusing different modalities at the input level, whereas contrastive learning allows a single modality to capture intra-modality relationships. Experiments on three different genres of multimodal classification datasets demonstrate that the proposed lightweight framework achieves performance comparable to the most competitive heavyweight state-of-the-art models and, in some cases, even outperforms them.

## Instructions for using the resource

- utils.py contains methods for training and evaluation
- model.py contains classification model and projector for contrastive learning process
- sh files used for experiment settings for different datasets
- dataset_preparation used to preprocess table data before extracting features, audio_utils used to extract audio features, extract_video.py used to extract images from videos
- bench files used for experiements on different datasets
- used datasets:
- mug benchmark: https://figshare.com/articles/dataset/MUG_a_Multimodal_Classification_Benchmark_on_Game_Data_with_Tabular_Textual_and_Visual_Fields/21454413
- cmu-mosi, mosei: https://drive.google.com/drive/folders/1A2S4pqCHryGmiqnNSPLv7rEg63WvjCSk
- MulDIC: https://github.com/chang26/MulDIC
