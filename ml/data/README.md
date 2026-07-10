# ml/data

Türkçe ABSA veri seti hazırlama ve ön işleme pipeline'ları.

## Sorumluluklar

- Ham veri temizleme (noktalama, unicode, emoji normalizasyonu)
- Tokenizasyon ve aspect span etiketleme (BIO/BIOES şeması)
- Eğitim / doğrulama / test bölme
- HuggingFace `datasets` formatına dönüştürme

## Klasör Yapısı

```
ml/data/
├── raw/          # İşlenmemiş ham veriler
├── processed/    # Temizlenmiş ve etiketlenmiş veriler
└── splits/       # train / val / test bölmeleri
```

## Veri Dosyaları GitHub'da Yok

Bu klasördeki `.xlsx` dosyaları **`.gitignore` ile repoya eklenmemiştir.**

**Neden?**
- Ham veri dosyalarını repoya eklemek iyi pratik değildir: versiyon geçmişi şişer, veri büyüdüğünde LFS migrasyonu gerekir ve kişisel/ticari veri yanlışlıkla paylaşılabilir.

Modelleri eğitmek için aşağıdaki dört dosyayı bu klasöre (`ml/data/`) yerleştir:

| Dosya adı | İçerik |
|---|---|
| `preprocessed_raw_10k.xlsx` | Ham, etiketlenmemiş 10k Türkçe yorum |
| `preprocessed_bio_10k.xlsx` | BIO şemasıyla etiketlenmiş veri |
| `preprocessed_bios_10k.xlsx` | BIOS şemasıyla etiketlenmiş veri |
| `preprocessed_bioes_10k.xlsx` | BIOES şemasıyla etiketlenmiş veri |

Her dosya Türkçe e-ticaret ve konaklama yorumları içerir.
Etiketler: aspect span + polarity (`positive` / `negative` / `neutral`).

## İleride

Veri seti büyüdüğünde ya da CI/CD pipeline'larına dahil edilmesi gerektiğinde
[Git LFS](https://git-lfs.com/) veya [DVC](https://dvc.org/) kullanılabilir.
