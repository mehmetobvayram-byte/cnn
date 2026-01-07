# Rock Paper Scissors CNN Sınıflandırma

PyTorch kullanarak Rock Paper Scissors (Taş-Kağıt-Makas) el işaretlerini sınıflandıran CNN modeli.

## Proje Özeti

Kaggle'dan alınan Rock Paper Scissors görüntü veri seti kullanılarak, 3 sınıf (rock, paper, scissors) için CNN modeli eğitilmiştir. Proje Jupyter Notebook formatındadır.

## Uygulanan Teknikler

### Veri İşleme
- Kagglehub ile otomatik veri indirme
- Train/Validation split (%70/%30)
- Data augmentation: rotasyon, yatay çevirme, renk değişimleri
- ImageNet normalizasyonu

### Model Mimarisi
- 3 Convolutional blok (32, 64, 128 kanal)
- Batch Normalization
- Max Pooling ve Dropout
- Adaptive Average Pooling
- Fully Connected katmanlar (512 → 256 → 3)
- **Parametre Sayısı**: ~3.6 milyon

### Eğitim
- Optimizer: Adam (lr=0.001)
- Loss: Cross Entropy
- Learning Rate Scheduler: ReduceLROnPlateau
- Batch Size: 32
- Epoch: 20
- Otomatik checkpoint kaydetme

### Görselleştirme
- Eğitim geçmişi grafikleri (loss/accuracy)
- Confusion matrix
- Tek görüntü tahmini ile görsel sonuçlar

## Veri Seti

- **Kaynak**: [Kaggle - Rock Paper Scissors](https://www.kaggle.com/datasets/drgfreeman/rockpaperscissors)
- **Toplam Görüntü**: 2,188
  - Rock: 726
  - Paper: 712
  - Scissors: 750
- **Eğitim**: 1,531 görüntü
- **Validation**: 657 görüntü
- **Görüntü Boyutu**: 300×300 piksel

## Kurulum

1. **Environment oluştur:**
```bash
conda env create -f environment.yml
conda activate cnn-project
```

2. **Jupyter Notebook başlat:**
```bash
jupyter notebook
```

3. **Notebook'u aç:** `cnn_rock_paper_scissors.ipynb`

## Kullanım

Notebook'u hücre hücre çalıştırın. İş akışı:

1. Kütüphaneleri yükleme
2. Veri setini indirme (kagglehub)
3. Train/Validation split
4. Model tanımı
5. Eğitim (20 epoch)
6. Sonuçları görselleştirme
7. Model testi

Eğitim tamamlandıktan sonra `predict_image()` fonksiyonu ile görüntü tahmini yapılabilir.

## Çıktılar

### Model Performansı

Eğitim sonrası elde edilen sonuçlar:

- **Validation Accuracy**: %98
- **Macro Average F1-Score**: 0.98

**Sınıf Bazlı Metrikler:**
- **Paper**: Precision: 0.99, Recall: 0.96, F1-Score: 0.98
- **Rock**: Precision: 0.98, Recall: 1.00, F1-Score: 0.99
- **Scissors**: Precision: 0.98, Recall: 0.99, F1-Score: 0.99

### Dosya Çıktıları

- `models/best_model.pth`: En iyi validation accuracy'ye sahip model checkpoint
- `results/training_history.png`: Eğitim ve validation loss/accuracy grafikleri
- `results/confusion_matrix.png`: Confusion matrix görselleştirmesi

### Eğitim Grafikleri

#### Eğitim Geçmişi (Loss ve Accuracy)

![Training History](results/training_history.png)

#### Confusion Matrix

![Confusion Matrix](results/confusion_matrix.png)

## Teknolojiler

- PyTorch
- torchvision
- numpy, pandas
- matplotlib, seaborn
- scikit-learn
- kagglehub

## Proje Yapısı

```
sinirprojem/
├── cnn_rock_paper_scissors.ipynb
├── environment.yml
├── requirements.txt
├── README.md
├── data/rockpaperscissors/    # Otomatik oluşturulur
├── models/                    # Otomatik oluşturulur
└── results/                   # Otomatik oluşturulur
```
