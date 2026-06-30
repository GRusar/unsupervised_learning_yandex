# Кластеризация сигналов сцинтилляционного детектора

Решение задачи [Signal Types Classification](https://www.kaggle.com/competitions/signal-types-classification) на Kaggle.

## Задача

Кластеризация 23 479 сигналов с паратерфенилового сцинтиллятора на три группы:
- **Кластер 0** — нейтроны
- **Кластер 1** — гамма-кванты
- **Кластер 2** — аномальные / неидентифицируемые сигналы

## Решение

Всё решение находится в `solution.ipynb`:

1. Загрузка и предобработка данных
2. EDA — PSD-гистограммы, scatter-диаграммы, анализ формы сигналов
3. Feature Engineering — физически мотивированные признаки (PSD, PC2, τ, амплитуда)
4. Сравнение моделей: KMeans, GMM, DBSCAN→GMM, Agglomerative Clustering
5. Подбор гиперпараметров, выбор лучшей модели (GMM, diag, силуэт 0.507)
6. Формирование `submission.csv`

## Результат на Kaggle

Скриншот с лидерборда — в первой ячейке `solution.ipynb`.

## How to run

Данные (`Run200_Wave_0_1.txt`) скачиваются со страницы соревнования на Kaggle и кладутся в папку `data/`.

```bash
uv sync
uv run jupyter nbconvert --to notebook --execute solution.ipynb
```
Или запустить ноутбук вручную.