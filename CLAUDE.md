# ReviewOps AI

Türkçe aspect-based sentiment analysis platformu.

## Mimari Kararlar

- İki mod var: on-demand (Kafka yok) ve streaming (Kafka var)
- On-demand: kullanıcı istediğinde çalışır, FastAPI + PostgreSQL + Redis
- Streaming: 7/24 çalışır, Kafka ile multi-source veri akışı
- Domain: multi-domain (e-ticaret + konaklama)
- Frontend: React
- NLP: BERTurk fine-tuning, aspect extraction + sentiment classification ayrı modeller
- LLM: sadece haftalık rapor özetleri için (GPT-4o mini veya Claude API)
- Kafka sadece streaming modda açılır, docker-compose.streaming.yml ile

## Geliştirme Sırası

1. ML Core: veri temizleme, baseline model, BERTurk fine-tuning
2. Backend: FastAPI, PostgreSQL, Docker Compose
3. Collectors + Redis cache
4. React frontend
5. LLM + n8n otomasyon
6. Streaming mod + Kafka
7. Benchmark modülü (model karşılaştırma)

## Veri Seti

- 4 Excel dosyası: preprocessed_raw, bio, bios, bioes — 10k Türkçe yorum
- BIO ve BIOES etiketli, aspect + polarity (positive/negative/neutral)
- ml/data/ klasöründe saklanıyor

## Teknoloji Kararları

- Kafka: sadece streaming modda, on-demand'de gereksiz
- Kubernetes: yok, Docker Compose yeterli
- Redis: dashboard sorgu cache'i için
- n8n: haftalık rapor e-posta otomasyonu
- MLflow: model versiyonlama ve deney takibi
