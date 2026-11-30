# Лабораторна робота 4. Transformers (NLP, GLUE MRPC)

Виконали студенти групи КА-33: Щерінський Андрій, Ковешнікова Анастасія.

## Вміст репозиторію

* `омсм4.ipynb` — ноутбук з fine-tuning моделей `bert-base-uncased` та `roberta-base`, оцінкою метрик та розбором помилок
* `transformers_comparison.csv` — порівняльна таблиця параметрів, якості та швидкодії моделей на тестовій вибірці MRPC
* `training_metrics_lab4.png` — графіки функції втрат та F1-score на валідації по епохах
* `config.json`, `tokenizer.json` — конфігурація та токенізатор навченої моделі `bert-base-uncased`
* `config (1).json`, `tokenizer (1).json` — конфігурація та токенізатор навченої моделі `roberta-base`
```[cite: 110]
