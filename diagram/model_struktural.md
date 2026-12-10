# Diagram model struktural

Diagram berikut menampilkan sembilan jalur pada keluaran SmartPLS. Label jalur menunjukkan koefisien β. Label di dalam konstruk endogen mencantumkan R².

```mermaid
flowchart LR
  PE["Performance Expectancy"] -->|0.157| AT["Attitude · R² 0.372"]
  FC["Facilitating Condition"] -->|0.208| EE["Effort Expectancy · R² 0.043"]
  EE -->|0.133| AT
  SI["Social Influence"] -->|0.189| AT
  PR["Perceived Risk"] -->|−0.181| AT
  TG["Trust in Government"] -->|0.204| AT
  DL["Digital Literacy"] -->|0.125| AT
  AT -->|0.531| BI["Behavioural Intention · R² 0.403"]
  FC -->|0.215| BI
```

Nilai *p* dan interval kepercayaan tercantum dalam [tabel hasil bootstrapping](../smartpls/inner_model_9_hipotesis_agregat.csv).
