# Лабораторная работа №18: Прогнозирование стоимости жилья

Итоговый проект по дисциплине **«Введение в разработку интеллектуальных систем»**.

- **Автор:** Шурманова Диляра Рафисовна
- **Группа:** 16-502
- **Институт и вуз:** ИИРСИ КФУ (Казанский (Приволжский) федеральный университет)
- **Преподаватель:** Седых Виктория Вячеславовна
- **Год:** 2026

## О проекте

Интеллектуальная система прогнозирования рыночной стоимости жилья по 8 характеристикам объекта недвижимости (`area`, `rooms`, `floor`, `year_built`, `distance_to_center`, `house_type`, `district`, `condition`).

- **Тип задачи:** табличная регрессия (`SEED = 42`)
- **Выбранная модель:** `GradientBoostingRegressor(max_depth=2, random_state=42)` + `HousingFeatureEngineer` (`house_age`, `area_per_room`, `is_central`) внутри `Pipeline`
- **Результаты на однократном тесте (`N = 300`):**
  - `RMSE = 28.4312`
  - `MAE = 17.6821`
  - `R² = 0.9309`
  - `MAPE = 21.8667%`
- **Независимая проверка (`N = 501`, `SEED = 2026`):** `R² = 0.9300`, `MAE = 21.0222`

## Структура репозитория

```text
.
├── lab18_housing_price_prediction.ipynb   # Основной Jupyter Notebook (EDA, эксперименты, тест, прототип, независимая проверка)
├── requirements.txt                       # Зависимости проекта
├── README.md                              # Описание и инструкции по запуску
├── .gitignore
├── data/
│   └── housing_raw.csv                    # Исходный датасет (1530 строк, до очистки дубликатов)
├── artifacts/
│   └── *.png                              # Графики EDA, сравнения моделей, остатков, SHAP и устойчивости к шуму
└── docs/
    ├── LR18_Otchet_Prognos_Zhilja.docx    # Итоговый отчёт (DOCX)
    └── LR18_Prezentatsiya_Prognos_Zhilja.pptx  # Презентация для защиты (PPTX)
```

## Быстрый запуск

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook lab18_housing_price_prediction.ipynb
```

Выполните **Run All** (веб-интерфейс **Gradio** запустится в разделе 10 и сформирует публичную ссылку `gradio.live`) — ноутбук воспроизводимо переобучит пайплайн, проведёт все эксперименты и сохранит модель (`intelligent_system_model.joblib`) и таблицы метрик (`metrics.json`, `comparison.csv`, `experiments.csv`, `errors.csv`, `checks.csv`) в папку `artifacts/`.
