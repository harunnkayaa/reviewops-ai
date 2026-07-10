# ReviewOps AI

Türkçe metinler üzerinde **Aspect-Based Sentiment Analysis (ABSA)** gerçekleştiren bir AI platformu.

## Ne Yapar?

Müşteri yorumlarını, sosyal medya paylaşımlarını ve herhangi bir Türkçe metni alarak:
- **Aspect** tespiti: Metnin hangi konuları (ürün kalitesi, fiyat, kargo, müşteri hizmetleri vb.) ele aldığını belirler
- **Sentiment** analizi: Her aspect için duygu durumunu (pozitif / negatif / nötr) sınıflandırır
- **Gerçek zamanlı** akış desteğiyle yüksek hacimli veri işler

## Mimari

```
reviewops-ai/
├── services/
│   ├── api/          # FastAPI REST & WebSocket katmanı
│   ├── nlp/          # ABSA model çıkarım servisi
│   ├── collectors/   # Veri toplama adaptörleri
│   └── streaming/    # Kafka tabanlı gerçek zamanlı işleme
├── ml/
│   ├── data/         # Veri seti hazırlama ve ön işleme
│   ├── training/     # Model eğitim pipeline'ları
│   └── experiments/  # MLflow deney takibi
├── frontend/         # Kullanıcı arayüzü
└── docker/           # Container tanımları ve compose dosyaları
```

## Hızlı Başlangıç

```bash
# Bağımlılıkları kur
pip install -r requirements.txt

# Ortam değişkenlerini ayarla
cp .env.example .env

# Servisleri başlat
docker compose -f docker/docker-compose.yml up
```

## Teknoloji Yığını

| Katman | Teknolojiler |
|--------|-------------|
| API | FastAPI, Uvicorn, Pydantic |
| NLP | Transformers (HuggingFace), PyTorch |
| Veritabanı | PostgreSQL (asyncpg), SQLAlchemy |
| Cache | Redis |
| Streaming | Apache Kafka |
| ML Ops | MLflow, scikit-learn, datasets |
