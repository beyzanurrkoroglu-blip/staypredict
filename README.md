# StayPredict

Workintech Data Scientist bireysel bitirme projesi. Amaç, otel rezervasyonlarının iptal riskini makine öğrenmesiyle tahmin edip sonuçları Streamlit üzerinden sunan bir karar destek sistemi geliştirmektir.

Hotel Booking Demand veri seti proje tanımına göre 119.390 satır ve 32 sütun içerir. Oteller City Hotel ve Resort Hotel, hedef değişken ise `is_canceled` alanıdır.

## WSL Ubuntu üzerinde kurulum

Proje kökünde ilk kurulum için Python 3.12 ile şu komutları çalıştırın.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip check
```

Sonraki terminal oturumlarında yalnızca `source .venv/bin/activate` yeterlidir. VS Code'da “Python: Select Interpreter” komutuyla `.venv/bin/python` dosyasını seçin. Notebook kullanırken aynı ortamı çekirdek olarak seçin.

## Dizinler

- `data/raw/` özgün veriler, `data/processed/` işlenmiş veriler için ayrılmıştır.
- `notebooks/` keşif çalışmalarını, `src/` tekrar kullanılabilir Python kodunu barındırır.
- `models/` eğitilmiş modeller, `app/` Streamlit uygulaması içindir.
- `reports/figures/` rapor görselleri, `tests/` testler içindir.

Proje kurulum aşamasındadır. Veri analizi ve modelleme henüz başlamamıştır.
