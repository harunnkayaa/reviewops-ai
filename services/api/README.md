# services/api

FastAPI tabanlı REST ve WebSocket API katmanı.

## Sorumluluklar

- Analiz isteklerini karşılar ve NLP servisine yönlendirir
- Kimlik doğrulama ve yetkilendirme
- Rate limiting ve istek doğrulama
- WebSocket üzerinden gerçek zamanlı sonuç akışı
- SQLAlchemy ile veritabanı etkileşimi

## Çalıştırma

```bash
uvicorn services.api.main:app --reload --port 8000
```
