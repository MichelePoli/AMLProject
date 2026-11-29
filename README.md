# Real-time Domain Adaptation in Semantic Segmentation

How much does a real-time segmentation network lose when it moves from urban to rural satellite imagery, and how much can we recover without target labels?

This was our team project for Advanced Machine Learning at Politecnico di Torino (2024/25). The authors are Mario Attrovio, Giorgia Ghisolfo and Michele Russo.

📄 **Full report:** [report.pdf](report.pdf)

## The problem

[LoveDA](https://github.com/Junjue-Wang/LoveDA) is a 0.3 m remote-sensing dataset of 5,987 images from Nanjing, Changzhou and Wuhan. It has two domains, urban (2,522 images) and rural (3,465), and 7 classes: background, building, road, water, barren, forest, agriculture. The domains differ in content: buildings cover 32% of urban pixels but only 8% of rural ones. They also differ in appearance: urban scenes have regular geometry, man-made materials and consistent object scales. Rural scenes are more homogeneous in colour and are driven by texture, vegetation and objects of widely varying size.

We train on **urban** (labelled source) and evaluate on **rural** (target). The setting is unsupervised domain adaptation, so no rural labels are used for training.

## What we did

1. **Baselines on the source domain.** We trained a classic segmentation network, DeepLabV2 with ResNet-101, and a real-time one, PIDNet-S. We compared accuracy, latency, FLOPs and parameters.
2. **Domain shift.** We measured the drop when the urban-trained PIDNet-S is tested on rural images.
3. **Data augmentation.** We tried geometric transforms (A1: flips, rotation), photometric transforms (A2: color jitter, blur), and both together.
4. **Domain adaptation.**
   - **Adversarial training** on the segmentation outputs ([Tsai et al., 2018](https://arxiv.org/abs/1802.10349)): a fully convolutional discriminator pushes source and target predictions toward the same distribution.
   - **DACS** ([Tranheden et al., 2021](https://arxiv.org/abs/2007.08702)): cross-domain mixed sampling. Classes cut from source images are pasted onto target images, and the model trains on the mix with source labels plus target pseudo-labels.
5. **Extensions.** We tested neural style transfer as preprocessing and alternative real-time networks (BiSeNetV1, BiSeNet-STDC, LinkNet). We also ran hyperparameter tuning (batch size, learning rate, adaptive λ) and compared loss functions (OHEM cross-entropy, cross-entropy, Dice, boundary loss).

## Results

**Source domain (urban):**

| Model | mIoU | Latency | FLOPs | Params |
|---|---|---|---|---|
| DeepLabV2 (ResNet-101) | 33.4% | 13.4 ms | 11.5 G | 62.2 M |
| PIDNet-S | **48.7%** | **9.2 ms** | 6.4 G | 7.7 M |

**Urban → rural (target), PIDNet-S:**

| Method | mIoU |
|---|---|
| No adaptation | 24.0% |
| + geometric augmentation (A1) | 29.9% |
| + photometric augmentation (A2) | **30.8%** |
| + adversarial training | 30.6% |
| + DACS | 30.6% |
| BiSeNet-STDC (extension) | **34.1%** |

What we learned:
- The domain shift halves accuracy, from 48.7% to 24.0% mIoU.
- Photometric augmentation alone (+6.8 mIoU points) recovers as much as adversarial training (+6.6) or DACS (+6.7). Color and lighting are a large part of the urban/rural gap.
- Adversarial training and DACS reach similar mIoU but fail on different classes. Adversarial training does well on forest and collapses on roads, while DACS is the reverse. That points to combining them.
- Architecture matters too. BiSeNet-STDC gave the best target-domain result.
- OHEM cross-entropy with batch size 16 was clearly the best setup. Small batches and boundary loss destabilised training.

## Repository

| Path | Contents |
|---|---|
| `report.pdf`, `report.tex` | The report (LaTeX source and PDF) |
| `TASK/` | One Colab notebook per experiment: `2a`/`2b` baselines, `3a` domain shift, `3b` augmentations, `4a` adversarial, `4b` DACS, `5_*` extensions |
| `TASK/Task5_HyperparameterTuning/`, `TASK/Task5_losses/` | Tuning and loss-function experiments |
| `RESULTS/` | Training curves and the per-step results tables |
| `image/` | Figures used in the report |

The notebooks were written for Google Colab with a GPU. `TASK/STDCNet813M_73.91.tar` holds the ImageNet-pretrained STDC backbone weights used by the BiSeNet-STDC notebook.

**Stack:** PyTorch, PIDNet, DeepLabV2, BiSeNet, Google Colab
