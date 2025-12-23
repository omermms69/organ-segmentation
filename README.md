# Organ Segmentation

Medikal görüntüler üzerinde organ segmentasyonu ve görüntü işleme projesi.

## Proje Hakkında

Bu proje, medikal görüntüler (MRI/CT) üzerinde organ tespiti ve segmentasyon çalışmalarını içermektedir. Derin öğrenme ve görüntü işleme teknikleri kullanılarak organ bölgelerinin otomatik olarak belirlenmesi hedeflenmiştir.

## İçerik

- **DesenKodla.ipynb**: Ana Jupyter notebook dosyası
  - Organ görüntülerinin seçimi ve görselleştirilmesi
  - Görüntü ön işleme
  - Segmentasyon algoritmaları
  - Model eğitimi ve değerlendirme
  - Görsel sonuçların analizi

## Özellikler

- Medikal görüntü analizi
- Organ segmentasyonu
- Görüntü işleme teknikleri
- Label/mask üretimi ve görselleştirme
- Model eğitimi ve test

## Kurulum

### Gereksinimler

```bash
pip install jupyter
pip install numpy
pip install matplotlib
pip install opencv-python
pip install scikit-learn
pip install torch torchvision  # veya tensorflow
pip install pillow
```

### Kullanım

1. Repository'yi klonlayın:
```bash
git clone https://github.com/omermms69/organ-segmentation.git
cd organ-segmentation
```

2. Jupyter Notebook'u başlatın:
```bash
jupyter notebook DesenKodla.ipynb
```

3. Notebook'u çalıştırarak sonuçları görüntüleyin

## Notebook İçeriği

Notebook şu adımları içermektedir:

1. **Veri Yükleme ve Görselleştirme**
   - Organ görüntülerinin seçimi
   - İmage ve label çiftlerinin gösterimi
   - En iyi örneklerin belirlenmesi

2. **Ön İşleme**
   - Görüntü normalizasyonu
   - Boyut ayarlama
   - Augmentasyon

3. **Segmentasyon**
   - Organ bölgelerinin tespiti
   - Maske oluşturma
   - Sonuçların değerlendirilmesi

4. **Görselleştirme**
   - Orijinal görüntüler
   - Segmentasyon maskeleri
   - Karşılaştırmalı sonuçlar

## Teknik Detaylar

### Kullanılan Teknolojiler

- **Python 3.x**
- **Jupyter Notebook**: Interaktif geliştirme ortamı
- **NumPy**: Numerik hesaplamalar
- **Matplotlib**: Veri görselleştirme
- **OpenCV**: Görüntü işleme
- **PyTorch/TensorFlow**: Derin öğrenme framework'leri

### Veri Yapısı

Proje, görüntü-label çiftleri üzerinde çalışır:
- `img1, img2, img3...`: Orijinal organ görüntüleri
- `label1, label2, label3...`: Karşılık gelen segmentasyon maskeleri

## Notlar

- Notebook dosyası (DesenKodla.ipynb) görsel çıktılar içermektedir
- Dosya boyutu: ~25MB
- Embedded görüntüler notebook içinde saklanmaktadır

## Katkıda Bulunma

Katkılarınızı bekliyoruz! Pull request göndermekten çekinmeyin.

## Lisans

Bu proje MIT lisansı altında lisanslanmıştır.

## İletişim

GitHub: [@omermms69](https://github.com/omermms69)

---

**Not**: Bu proje eğitim ve araştırma amaçlıdır. Medikal uygulamalarda kullanılmadan önce detaylı validasyon gerektirir.
