# ml/training

Model eğitim ve ince ayar (fine-tuning) pipeline'ları.

## Sorumluluklar

- BERTurk / mBERT / XLM-R tabanlı ABSA modeli ince ayarı
- Eğitim konfigürasyon yönetimi (YAML / argparse)
- MLflow ile deney loglama
- Checkpoint kaydetme ve model dışa aktarma

## Çalıştırma

```bash
python ml/training/train.py --config ml/training/configs/base.yaml
```
