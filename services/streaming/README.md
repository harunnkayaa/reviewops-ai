# services/streaming

Apache Kafka tabanlı gerçek zamanlı mesaj işleme katmanı.

## Sorumluluklar

- Kafka producer: Toplanan ham metinleri topic'e yazar
- Kafka consumer: Mesajları okur, NLP servisine gönderir, sonuçları depolar
- Akış hızı kontrolü ve hata yönetimi
- Dead-letter queue desteği

## Topic Şeması

| Topic | Açıklama |
|-------|----------|
| `raw-reviews` | Toplayıcılardan gelen ham yorumlar |
| `absa-results` | NLP servisinden dönen analiz sonuçları |
| `dlq-errors` | İşlenemeyen mesajlar |
