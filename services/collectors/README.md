# services/collectors

Çeşitli kaynaklardan Türkçe yorum ve metin toplayan adaptörler.

## Sorumluluklar

- E-ticaret platformlarından yorum çekme (scraping / API entegrasyonu)
- Sosyal medya akışı toplama
- Toplanan verileri temizleyip Kafka'ya veya doğrudan veritabanına yazma
- Zamanlanmış (cron) toplama görevleri

## Planlanan Adaptörler

- `trendyol.py` — Trendyol ürün yorumları
- `hepsiburada.py` — Hepsiburada ürün yorumları
- `twitter.py` — Twitter/X arama akışı
- `generic_rss.py` — Genel RSS kaynakları
