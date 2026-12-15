# ml-student-dropout

BMM4111 Makine Öğrenmesi dönem ödevi: tek veri kümesi üzerinde sınıflandırma, regresyon ve kümeleme.

## Veri
**Predict Students' Dropout and Academic Success**, UCI Machine Learning Repository (id 697),
CC BY 4.0 lisanslı. https://archive.ics.uci.edu/dataset/697
4424 öğrenci, 36 özellik. Dosya: `data/data.csv` (ayırıcı `;`).

## Klasörler
- `data/` – veri kümesi
- `notebooks/odev.ipynb` – tüm analiz (EDA, sınıflandırma, regresyon, kümeleme)
- `figures/` – not defterinin ürettiği grafikler

## Çalıştırma
**Yerelde:**
```
python -m venv .venv
.venv\Scripts\activate        # Linux/Mac: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/odev.ipynb   # ardından Run All
```
**Colab:** https://colab.research.google.com/github/mineokur/ml-student-dropout/blob/main/notebooks/odev.ipynb
Açıldıktan sonra **Runtime → Run all** ile çalıştırın; veri GitHub'dan otomatik okunur.
Colab'daki kütüphane sürümleri farklı olabileceğinden bazı skorlar son ondalıklarda değişebilir.

Tüm rastgelelik `RANDOM_STATE = 42` ile sabitlenmiştir; sonuçlar yeniden üretilebilir.
