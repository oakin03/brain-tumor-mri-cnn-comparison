# Brain Tumor MRI Classification: CNN Backbone Comparison

Follow-up research to my graduation project
[brain-tumor-mri-classification](https://github.com/oakin03/brain-tumor-mri-classification), which used a frozen ResNet18.
This study fine-tunes and compares three ImageNet-pretrained CNNs, **MobileNetV2**, **EfficientNetB3** and **DenseNet121**,
on the same four-class task (glioma, meningioma, no tumor, pituitary) using stratified k-fold cross-validation.

## Approach
- **Models:** each backbone gets a new `Dropout(0.3) → Linear(4)` head and is fine-tuned end to end
- **Augmentation:** random flip, rotation (±15°), translation, perspective distortion. DenseNet121 uses a lighter pipeline
- **Training:** Adam (lr = 1e-4; DenseNet121 also uses weight decay 5e-4), batch size 32, 20 epochs per fold, stratified k-fold CV
- **Evaluation:** classification report and confusion matrix on the held-out Testing split, learning curves per model

## Results
Recorded in the notebook on the 1,311-image Testing split:

| Model | Test accuracy | Macro F1 |
|---|---|---|
| MobileNetV2 | 0.97 | 0.97 |
| EfficientNetB3 | **0.98** | **0.98** |
| DenseNet121 | **0.98** | **0.98** |

The frozen ResNet18 baseline from the previous project reached about 0.93. Fine-tuning larger backbones raised test accuracy to 0.98.

## Dataset
[Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset) (Kaggle), 7,023 images in 4 classes.
It is not included in this repository. Download it and place it as:

```
data/
├── Training/   glioma/ meningioma/ notumor/ pituitary/
└── Testing/    glioma/ meningioma/ notumor/ pituitary/
```

## Getting started
```bash
pip install -r requirements.txt
jupyter notebook notebooks/cnn_model_comparison.ipynb
```
A CUDA GPU is strongly recommended: three models × k folds × 20 epochs is a long run on CPU.

---

# Beyin Tümörü MRI Sınıflandırma: CNN Mimarisi Karşılaştırması

Bu proje, dondurulmuş ResNet18 kullanan bitirme projemin
([brain-tumor-mri-classification](https://github.com/oakin03/brain-tumor-mri-classification)) devamı olan bir araştırma çalışması.
Aynı dört sınıflı görevde (glioma, meningioma, tümör yok, hipofiz) ImageNet üzerinde önceden eğitilmiş üç CNN'i,
**MobileNetV2**, **EfficientNetB3** ve **DenseNet121**'i, katmanlı k-katlı çapraz doğrulama ile ince ayar yaparak karşılaştırıyor.

## Yöntem
- **Modeller:** Her mimariye yeni bir `Dropout(0.3) → Linear(4)` katmanı eklendi ve model uçtan uca ince ayarla eğitildi
- **Veri artırma:** rastgele çevirme, döndürme (±15°), kaydırma, perspektif bozulması. DenseNet121 için daha hafif bir dönüşüm kullanıldı
- **Eğitim:** Adam (lr = 1e-4; DenseNet121'de ek olarak weight decay 5e-4), batch boyutu 32, her katmanda 20 epoch
- **Değerlendirme:** ayrılmış Testing bölümü üzerinde sınıflandırma raporu ve karmaşıklık matrisi, her model için öğrenme eğrileri

## Sonuçlar
Notebook'ta kayıtlı, 1.311 görsellik Testing bölümü üzerinde:

| Model | Test doğruluğu | Makro F1 |
|---|---|---|
| MobileNetV2 | 0,97 | 0,97 |
| EfficientNetB3 | **0,98** | **0,98** |
| DenseNet121 | **0,98** | **0,98** |

Önceki projedeki dondurulmuş ResNet18 yaklaşık 0,93'e ulaşmıştı. Daha büyük mimarilere ince ayar yapmak test doğruluğunu 0,98'e çıkardı.

## Veri seti
[Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset) (Kaggle), 4 sınıfta 7.023 görsel.
Veri seti repoya dahil değil. İndirip yukarıdaki `data/` yapısına yerleştirin.

## Çalıştırma
```bash
pip install -r requirements.txt
jupyter notebook notebooks/cnn_model_comparison.ipynb
```
CUDA destekli bir GPU şiddetle önerilir.
