# docker

Container tanımları ve orchestration yapılandırmaları.

## İçerik

| Dosya | Açıklama |
|-------|----------|
| `docker-compose.yml` | Tüm servisleri ayağa kaldırır |
| `Dockerfile.api` | API servisi imajı |
| `Dockerfile.nlp` | NLP çıkarım servisi imajı |
| `Dockerfile.streaming` | Kafka consumer imajı |

## Servisler

```bash
# Tüm servisleri başlat
docker compose up

# Sadece altyapıyı başlat (Kafka, Redis, PostgreSQL)
docker compose up kafka redis postgres

# Logları izle
docker compose logs -f api
```
