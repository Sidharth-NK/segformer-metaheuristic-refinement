# Overview
This repository contains the complete implementation, experiments, and results for the research paper:

*"Benchmarking Optimization Algorithms for Segmentation Transformer Networks on Indian Road Scene Understanding"*

We introduce a *hybrid two-stage pipeline* combining a fine-tuned *SegFormer* model with *five global optimization algorithms* as a *post-processing boundary refinement module:*

- Particle Swarm Optimization (PSO)
- Genetic Algorithm (GA)
- Differential Evolution (DE)
- Artificial Bee Colony (ABC)
- Simulated Annealing (SA)

The goal is to improve *boundary precision, mIoU, Dice Score, and Recall* on the *Indian Driving Dataset (IDD)* — one of the most challenging datasets due to unstructured road scenes.


# Abstract
Semantic segmentation plays a crucial role in autonomous driving. Transformer models like *SegFormer* provide excellent semantic understanding but often struggle with precise boundary alignment.
This research benchmarks *five metaheuristic optimization algorithms* as post-processing strategies to refine SegFormer predictions.

# Contributions
- Fine-tuned the SegFormer-B3 model on the Indian Driving Dataset (IDD) for domain-specific semantic segmentation
- Implemented a boundary-focused refinement pipeline using a fitness-driven metaheuristic optimization framework
- Benchmarked five global optimization algorithms — PSO, GA, DE, ABC, and SA — as post-processing enhancement methods
- Achieved measurable improvements in key evaluation metrics, including mIoU, Dice Score, and Recall
- Provided visual + quantitative comparisons
- Released a fully reproducible pipeline, implemented using Colab notebooks with organized experiment results.

## Dataset

This project uses the **Indian Driving Dataset (IDD)** for semantic segmentation.

- **Source**: Kaggle  
- **Dataset**: Indian Driving Dataset (IDD)  
- **Images**: 10,000+  
- **Classes**: 34 semantic classes  
- **Format**: JPG images with JSON annotations  

Dataset link:  
https://www.kaggle.com/datasets/manjotpahwa/indian-driving-dataset/data

**Note**:  
The dataset is **not included** in this repository due to size and licensing constraints.  
Users must download the dataset manually from Kaggle and configure the dataset path in the notebook.


# Project Structure

```
segformer-metaheuristic-refinement/
│
├── README.md
├── segmentation_research.pdf
│
├── notebooks/
│   └── segmentation_metaheuristic_pipeline.ipynb
│
└── results/   (optional, only if you want)
    ├── radar_chart.png
    ├── raw_vs_optimized.png
    └── training_curve.png
```

# Methodology
1. Dataset Processing

- Used IDD (Indian Driving Dataset)
- JSON annotations → grayscale masks
- 70/30 train-test split

2. SegFormer Fine-Tuning

- Loaded pretrained ADE20K SegFormer
- Modified head → 35 classes
- Trained with AMP (Automatic Mixed Precision)

3. Raw Mask Generation

- SegFormer produces initial predictions (raw masks).

4. Metaheuristic Post-Processing

- Algorithms operate along boundary pixels to refine mask geometry.
- Each algorithm optimizes a fitness function based on:
- Edge alignment
- Pixel confidence
- Boundary smoothness

5. Evaluation Metrics

- Accuracy
- mIoU
- Precision
- Recall
- Dice Score

## Results Summary

All five optimization algorithms improved segmentation performance over the raw SegFormer output, particularly in boundary-sensitive metrics.

- **PSO** achieved the most consistent improvement across **mIoU and Recall**
- **GA and DE** demonstrated strong refinement performance

(Refer to the research paper and result visualizations for detailed comparisons.)

---

## License

The **source code** in this repository is licensed under the **MIT License**.

The **Indian Driving Dataset (IDD)** is subject to its own license and is **not distributed** with this repository.

If you use this work in academic research, please provide appropriate citation.

