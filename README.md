# Kalp hastalığı tahmini · ilk makine öğrenmesi projesi

Bu repo, [@codenthia](https://instagram.com/codenthia) reel'inde anlatılan projenin kodudur.

**Soru:** Yapay zekâ kalp hastalığını önceden tahmin edebilir mi?

| Adım | Sonuç |
|---|---|
| Veri | 302 hasta, 13 ölçüm (UCI Heart Disease, Cleveland) |
| Eğitim / test | 241 / 61 hasta |
| Tek karar ağacı | eğitimde %100, testte %72,1 → ezber (overfitting) |
| Random Forest (100 ağaç) | testte %78,7 (48/61) |
| En önemli 3 ölçüm | göğüs ağrısı tipi, ulaşılan en yüksek nabız, efor testinde EKG (ST) |

> Eğitim amaçlıdır, tanı aracı değildir.

## Çalıştır

```bash
pip install -r requirements.txt
jupyter notebook kalp_hastaligi_tahmini.ipynb
```

Ya da notebook'u Google Colab'a yükleyip `heart.csv` dosyasını yanına koy.

## Veri ve kaynak

Janosi, A., Steinbrunn, W., Pfisterer, M., Detrano, R. (1988). *Heart Disease* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C52P4X (CC BY 4.0)

`heart.csv`, bu veri setinin Kaggle'da yaygın kullanılan 303 satırlık sürümüdür. Bu kopyada `target = 1` orijinaldeki *hastalık yok*, `target = 0` *hastalık var* anlamına gelir.
