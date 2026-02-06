# Truck_art_classifier-
Pakistani Truck Art Style Classifier - Experimental study on class imbalance and data scarcity in cultural image classification.
# Pakistani Truck Art Style Classifier
## 🔬 An Experimental Study on Class Imbalance and Data Scarcity in Cultural Image Classification

[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)](https://tensorflow.org)
[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Author:** Tajwer | **Date:** February 2, 2026 | **Status:** Educational Research Project

---

## 📋 Table of Contents
- [Overview](#overview)
- [Research Question](#research-question)
- [The Challenge](#the-challenge)
- [Methodology](#methodology)
- [Results](#results)
- [Key Findings](#key-findings)
- [Lessons Learned](#lessons-learned)
- [Future Work](#future-work)
- [For Beginners](#for-beginners)

---

## 🎯 Overview

This project investigates the impact of **severe class imbalance** and **data scarcity** on deep learning model performance, using Pakistani truck art as a culturally-specific case study.

Unlike typical ML tutorials that use clean, balanced datasets, this project deliberately explores **real-world constraints**:
- Limited image availability for cultural categories
- Extreme class imbalance (10-47 images per class)
- Quality vs. quantity tradeoffs
- Statistical reliability of small validation sets

**Goal:** Document failure modes and extract valuable learning insights rather than achieve perfect accuracy.

---

## ❓ Research Question

**How does extreme class imbalance affect CNN classification performance when working with limited, culturally-specific image data?**

Sub-questions:
- Can high-quality images compensate for small dataset size?
- At what point do validation metrics become statistically unreliable?
- How effective is transfer learning with <50 images per class?

---

## 🚧 The Challenge

### Cultural Data Scarcity

Pakistani truck art represents a unique visual domain with:
- ✅ Rich cultural significance
- ❌ Limited online image availability
- ❌ Many low-quality/pixelated images
- ❌ Ambiguous style boundaries between categories

### The Dataset Reality

| Category | Training Images | Validation Images | Quality |
|----------|----------------|-------------------|---------|
| Geometric | 36 | 8 | Mixed |
| Portrait | 36 | 9 | Good |
| Floral | 28 | 7 | Mixed |
| **Calligraphy** | **10** | **2** | **Limited** |

**Total:** 139 images (far below the recommended 50-100 per class)

---

## 🔬 Methodology

### Model Architecture
- **Base:** MobileNetV2 (pre-trained on ImageNet)
- **Approach:** Transfer Learning
- **Custom Layers:** GlobalAveragePooling → Dense(128) → Dropout(0.3) → Dense(4)
- **Input Size:** 224×224×3
- **Optimizer:** Adam (lr=0.001)

### Data Augmentation
Applied to compensate for small dataset:
- Rotation (±15°)
- Width/Height shift (±10%)
- Shear transformation
- Zoom (±10%)
- Horizontal flip

### Training
- **Epochs:** 15
- **Batch Size:** 16
- **Validation Split:** 20%

---

## 📊 Results

### Overall Performance
- **Training Accuracy:** 94.0%
- **Validation Accuracy:** 61.0%
- **Overfitting Gap:** 33.0% ⚠️

### Per-Class Accuracy (Validation Set)

| Class | Accuracy | Sample Size | Reliability |
|-------|----------|-------------|-------------|
| **Calligraphy** | **100%** | **2 images** | ❌ **Unreliable** |
| Floral | 71.4% | 7 images | ⚠️ Low confidence |
| Portrait | 55.6% | 9 images | ⚠️ Moderate |
| Geometric | 50.0% | 8 images | ⚠️ Essentially random |

---

## 🔍 Key Findings

### 1. **The "100% Accuracy" Myth**

**Calligraphy achieved 100% accuracy - but this is meaningless.**

**Why?**
- Only 2 validation samples
- 2/2 correct = 100%, but statistically insignificant
- Like flipping a coin twice and concluding it always lands heads

**Lesson:** Metrics require sufficient sample size (~30+ minimum)

---

### 2. **Small Validation Sets Are Unreliable**

With only 2-9 validation images per class:
- High variance in accuracy estimates
- Random chance dominates over real performance
- Cannot distinguish luck from learning

**Minimum recommended:** 
- 30+ validation samples per class for binary decisions
- 10+ for rough performance estimates

---

### 3. **Quality Cannot Replace Quantity**

Even with:
- ✅ High-quality, hand-curated images
- ✅ Pre-trained transfer learning model
- ✅ Data augmentation techniques

**Below ~30-40 images per class, models struggle to generalize.**

---

### 4. **Severe Overfitting with Small Data**

**Training: 94% | Validation: 61% = 33% gap**

Model memorized training data rather than learning generalizable patterns.

**Indicators:**
- Training accuracy keeps climbing
- Validation accuracy plateaus/decreases
- Model "knows" training images by heart but fails on new ones

---

### 5. **Real-World Data Collection is Hard**

**Challenges faced:**
- Repetitive images across Google searches
- Low resolution / pixelated photos
- Similar-looking trucks across categories
- Limited diversity in available photos
- Watermarked or cropped images

**This is the norm, not the exception, in specialized domains.**

---

## 💡 Lessons Learned

### For Machine Learning Practice

1. **Always question your metrics**
   - 100% accuracy doesn't mean success if sample size is tiny
   - Look at confusion matrix, not just overall accuracy
   - Check class-wise performance, not just averages

2. **Data quantity matters more than we'd like**
   - Quality images can't fully compensate for insufficient quantity
   - Transfer learning helps but has limits
   - ~50+ images per class is minimum for decent performance

3. **Overfitting is real and common**
   - Small datasets → model memorizes instead of learns
   - Gap between train/val accuracy indicates problem
   - Regularization (dropout, augmentation) helps but isn't magic

4. **Real-world ML is messy**
   - Perfect datasets are rare
   - Data collection often takes longer than model building
   - Domain-specific challenges require creative solutions

---

### For Research Methodology

1. **Document failures honestly**
   - Failed experiments teach as much as successful ones
   - Sharing limitations helps the community
   - Scientific integrity > impressive numbers

2. **Statistical significance matters**
   - Small sample sizes = unreliable conclusions
   - Always report confidence intervals or sample sizes
   - Avoid overgeneralizing from limited data

3. **Iterate based on learnings**
   - This project informs next version
   - Build on failures systematically
   - Show growth through iteration

---

## 🚀 Future Work

### Immediate Next Steps
1. **Build Version 2** with balanced dataset (50+ per class)
2. **Cross-validation** for more robust metrics
3. **Collect more calligraphy images** to test if 100% was real

### Advanced Techniques to Explore
- **Few-shot learning** (learn from 5-10 examples)
- **Synthetic data generation** (GANs, diffusion models)
- **Semi-supervised learning** (use unlabeled truck art images)
- **Active learning** (intelligently select which images to label)

### Research Directions
- How effective are modern few-shot learning techniques on cultural image datasets?
- Can synthetic augmentation preserve cultural authenticity?
- What's the minimum viable dataset size for transfer learning across domains?

---

## 👥 For Beginners

If you're new to machine learning, here's what this project teaches:

### ✅ Good Practices Demonstrated
- Using transfer learning for small datasets
- Applying data augmentation
- Analyzing per-class performance
- Honest documentation of limitations

### ❌ Common Mistakes Highlighted
- Trusting metrics on tiny validation sets
- Assuming more epochs = better performance
- Ignoring overfitting warnings
- Not checking class imbalance effects

### 🎓 Key Takeaways
1. **Sample size matters** - Don't trust 100% on 2 samples
2. **Balance matters** - Imbalanced data = biased models
3. **Real data is messy** - Tutorials hide this complexity
4. **Critical thinking > blind optimization** - Question your results

---

## 📚 Technologies Used

- **TensorFlow 2.x / Keras** - Deep learning framework
- **MobileNetV2** - Transfer learning base model
- **Python** - Implementation language
- **NumPy** - Numerical operations
- **Matplotlib/Seaborn** - Visualization
- **Google Colab** - Training environment

---

## 📖 References & Inspiration

- [TensorFlow Transfer Learning Guide](https://www.tensorflow.org/tutorials/images/transfer_learning)
- Research on few-shot learning for cultural heritage
- Studies on minimum dataset sizes for CNNs
- Statistical significance in ML evaluation

---

## 🤝 Acknowledgments

This project was built as part of my journey toward **EDISS (Erasmus Mundus in Data-Intensive and Intelligent Software Systems)** application in 2028.

**Why this approach?**  
Rather than only showcasing perfect results, I believe in documenting the learning process - including failures and limitations. This reflects the iterative, experimental nature of real research.

---

## 📫 Contact

**Tajwer**  
GitHub: [@T-ajwer](https://github.com/T-ajwer)  
LinkedIn: linkedin.com/in/tajwer-fatima-71822130b  
Email: tajwerfatima78@gmail.com

---

## 📄 License

MIT License - Feel free to learn from and build upon this work!

---

**⭐ If this helped you understand class imbalance or small dataset challenges, please star the repo!**

---

*Built with 💙 and lessons learned from unexpected 100% accuracy*