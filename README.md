# Star Classification with Logistic Regression

Небольшой ML-проект по задаче классификации звёзд с использованием `LogisticRegression`.


## Датасет

Используется датасет (https://www.kaggle.com/competitions/star-type-classification/) со звездными признаками, содержащий следующие признаки:
- `Vmag`
- `Plx`
- `ePlx`
- `B-V`
- `SpType`
- `Amag`

Целевая переменная:
- `TargetClass`

В ноутбуке используются файлы:
- `train_star.csv`
- `test_star.csv`


## Цель проекта

Построить модель классификации, которая определяет класс звезды по числовым и категориальным признакам.


## Что сделано в ноутбуке

- загрузка и первичный просмотр данных;
- проверка структуры датасета;
- обработка признака `SpType`;
- разбор `SpType` на отдельные компоненты:
  - `spectraltype`
  - `number`
  - `luminosity`
- заполнение пропусков;
- кодирование целевой переменной `TargetClass` через `LabelEncoder`;
- кодирование категориальных признаков через `OrdinalEncoder`;
- балансировка классов с помощью `RandomUnderSampler`;
- разделение данных на train/test;
- обучение модели `LogisticRegression`;
- оценка модели по метрикам:
  - Accuracy
  - Precision
  - Recall
  - F1-score
- построение confusion matrix;
- получение предсказаний для тестового набора данных.


## Используемые инструменты

- Python
- pandas
- numpy
- scikit-learn
- imbalanced-learn
- matplotlib
- seaborn
- Jupyter Notebook


## Структура проекта

```bash
.
├── data/
│   ├── train_star.csv
│   └── test_star.csv
├── logreg2.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```


## Результат

В ноутбуке выполняется предобработка данных, кодирование признаков, балансировка классов и обучение модели логистической регрессии, после чего модель оценивается на тестовой выборке.


## Как запустить

1. Клонировать репозиторий.

2. Установить зависимости

3. Положить файлы `train_star.csv` и `test_star.csv` в папку `data/`.

4. Открыть ноутбук

5. Запустить `logreg2.ipynb`.