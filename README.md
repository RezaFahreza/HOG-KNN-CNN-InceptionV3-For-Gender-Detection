# Comparative Analysis of HOG+KNN & CNN InceptionV3 for Gender Detection

This project compares two different approaches for gender classification based on facial images: a classical machine learning pipeline and a deep learning-based method.

## 🧪 Methods Compared

### 1. HOG + KNN
- **Feature Extraction**: Histogram of Oriented Gradients (HOG)
- **Classifier**: K-Nearest Neighbors (KNN)
- Lightweight and interpretable; suitable for simple datasets.

### 2. CNN InceptionV3
- **Approach**: Deep learning using transfer learning
- **Architecture**: InceptionV3
- Fine-tuned on the target dataset for improved generalization and performance.

## 📊 Evaluation Metrics

| Metrics     | HOG+KNN | InceptionV3 |
|-------------|---------|-------------|
| Accuracy    | 84%     | 96%         |
| Precision   | 85%     | 96%         |
| Recall      | 85%     | 96%         |
| F1-Score    | 84%     | 96%         |

## ✅ Conclusion

- **InceptionV3** outperforms **HOG+KNN** in all evaluation metrics, demonstrating the advantage of deep learning for complex image classification tasks.
- **HOG+KNN**, while less accurate, offers simplicity and interpretability for lightweight applications.
