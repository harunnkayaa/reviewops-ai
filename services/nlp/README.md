# services/nlp

Türkçe ABSA model çıkarım (inference) servisi.

## Sorumluluklar

- HuggingFace Transformers tabanlı ABSA modelini yükler ve çıkarım yapar
- Aspect span tespiti ve duygu sınıflandırması
- Toplu (batch) ve tekil metin işleme
- Model önbellekleme ve sıcak yükleme (warm loading)

## Desteklenen Görevler

| Görev | Açıklama |
|-------|----------|
| Aspect Extraction | Metinden aspect ifadelerini çıkarır |
| Sentiment Classification | Her aspect için pozitif/negatif/nötr etiket atar |
| End-to-End ABSA | Tek adımda çıkarım + sınıflandırma |
