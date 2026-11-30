# ai-apps: YAZ-YZ Uygulamaları

Yapay Zeka Uygulamaları dersinde her hafta paylaşılan Jupyter Notebook dosyaları.
Tüm notebook'lar kendi ortamımda baştan sona çalıştırıldı, kod hücreleri hatasız ve çıktılar notebook içinde kayıtlı.

| Klasör | Konu | Notebook | Veri |
|---|---|---|---|
| [Week-02](Week-02) | NumPy | `numpy_lec.ipynb` | |
| [Week-03](Week-03) | pandas | `pandas.ipynb` \* | |
| [Week-04](Week-04) | Matplotlib & Seaborn | `matplotlib-ders.ipynb`, `seaborn.ipynb` | `spx.csv`, `iris.csv` |
| [Week-05](Week-05) | Linear & Logistic Regression | `linear_regression.ipynb` \*, `logistic_regression.ipynb` \* | `Company_data.csv`, `diabetes.csv` |
| [Week-06](Week-06) | k-Nearest Neighbors | `knn-lecture.ipynb` | `creditcard.csv` \*\* |
| [Week-07](Week-07) | Support Vector Machines | `svm-churn.ipynb` | `WA_Fn-UseC_-Telco-Customer-Churn.csv`, `bill_authentication.csv`, `iris.csv` |
| [Week-10](Week-10) | Decision Trees & Random Forest | `DT.ipynb`, `RF.ipynb` | `train.csv`, `test.csv` |

\* Bu haftanın materyali notebook yerine PDF olarak paylaşıldı (`pandas-ipynb-JupyterLab.pdf`, `linear_logistic.pdf`).
Notebook'lar PDF'teki kodlardan hücre hücre yeniden oluşturulup çalıştırıldı. Güncel kütüphanelerde kaldırılan birkaç
çağrı (ör. `DataFrame.append` yerine `pd.concat`) notebook başında belirtildiği şekilde güncellendi.

\*\* `creditcard.csv` 144 MB olduğu için GitHub'ın 100 MB dosya sınırını aşıyor ve repoya eklenmedi.
Notebook'u yeniden çalıştırmak için dosyayı `Week-06` klasörüne koymak yeterli.

## Ortam

```
Python        3.10
numpy         2.2.6
pandas        2.3.3
scikit-learn  1.7.2
matplotlib    3.10.9
seaborn       0.13.2
```

Kurulum ve çalıştırma:

```bash
pip install -r requirements.txt
jupyter lab
```
