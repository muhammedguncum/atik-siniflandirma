# Derin Öğrenme ile Geri Dönüşüm Atıklarının Sınıflandırılması

Atık fotoğraflarını altı sınıfa (karton, cam, metal, kâğıt, plastik, çöp) ayıran bir görüntü sınıflandırma modeli. Çanakkale Onsekiz Mart Üniversitesi Bilgisayar Mühendisliği bitirme projem (Aralık 2026).

**En yüksek test doğruluğu: %87,63** (380 test fotoğrafı)

## Nasıl çalışıyor?

- **Veri:** TrashNet, 2527 fotoğraf. %70 eğitim, %15 validasyon, %15 test olarak, sınıf oranları korunarak bölündü.
- **Model:** ImageNet üzerinde önceden eğitilmiş MobileNetV2 (dondurulmuş) ve üzerine eklenen sınıflandırma katmanları.
- **Araçlar:** Python, TensorFlow 2.22 / Keras, scikit-learn, Google Colab (GPU).

## Sonuçlar

Toplam 16 deney yapıldı. Öne çıkanlar:

| Deney | Test doğruluğu | En iyi validasyon doğruluğu |
|---|---|---|
| Temel model (ara katman yok, öğrenme oranı 0,001) | %84,21 | %84,70 |
| Öğrenme oranı 0,0001 | %76,84 | %76,52 |
| Öğrenme oranı 0,00001 | %33,95 | %37,70 |
| **256 nöronlu ara katman, dropout 0,3** | **%87,63** | %87,07 |
| 256 nöronlu ara katman, dropout 0,4 | %86,32 | %88,39 |
| Üç ara katman (256-256-256) | %85,26 | %87,07 |
| 256 nöronlu ara katman ve callback'ler | %86,05 | %86,02 |

- Sonucu en çok etkileyen parametre öğrenme oranı oldu.
- Ara katman sayısını üçe çıkarmak sonucu iyileştirmedi.
- Callback'ler doğruluğu artırmadı, ama 30 epoch'luk eğitimi 9. epoch'ta durdurdu.

Aşağıdaki grafikler callback'li son deneye aittir (test doğruluğu %86,05).

![Eğitim ve validasyon eğrileri](gorseller/egitim-egrileri.png)

![Karışıklık matrisi](gorseller/karisiklik-matrisi.png)

### Sınırlar

- En zayıf sınıf çöp (F1 0,59). Veri setinde bu sınıftan yalnızca 137 fotoğraf var.
- Deneylerin çoğu bir kez çalıştırıldı. En iyi modeller arasındaki fark birkaç fotoğraf olduğu için aralarında kesin bir sıralama yapılamaz.

## Dosyalar

| Dosya | İçerik |
|---|---|
| `atik_siniflandirma_son_deney.ipynb` | Callback'li son deney, çıktılarıyla birlikte |
| `atik_siniflandirma_v2.ipynb` | Parametre deneylerini sırayla çalıştıran defter (çıktısız) |

## Çalıştırma

1. Defteri Google Colab'da aç.
2. `Çalışma zamanı → Çalışma zamanı türünü değiştir → T4 GPU` seç.
3. `Tümünü çalıştır` de. Veri seti Kaggle'dan otomatik iner, bu depoda yer almaz.

Ağırlıklar rastgele başladığı için sonuçlar çalıştırmalar arasında biraz değişebilir.

## Benim payım

Bireysel proje. Başlangıç noktası Kaggle'daki hazır bir MobileNetV2 çalışmasıydı. Veri bölme oranlarını ve model katmanlarını değiştirdim, parametre deneylerini yapıp sonuçlarını karşılaştırdım.

## Kaynaklar

- Veri seti: Thung ve Yang (2016), TrashNet. [Kaggle: Garbage Classification](https://www.kaggle.com/datasets/asdasdasasdas/garbage-classification)
- Başlangıç defteri: ranaazeem, "Garbage-Classification using MobilenetV2 93% Acc", Kaggle
- Model: Sandler ve diğ. (2018), MobileNetV2
