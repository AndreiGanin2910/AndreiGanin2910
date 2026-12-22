<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AndreiGanin2910/AndreiGanin2910/main/assets/profile-header-dark.svg">
  <img src="https://raw.githubusercontent.com/AndreiGanin2910/AndreiGanin2910/main/assets/profile-header-light.svg" width="100%" alt="Андрей Ганин — Machine Learning Engineer · Competitive ML и Deep Learning">
</picture>

**[Портфолио ↗](https://andreiganin2910.github.io/)**　·　[Telegram](https://t.me/Andrei_diffurs)　·　[Kaggle](https://www.kaggle.com/qwertyyyy769492)　·　[Email](mailto:andreiganin09@gmail.com)

Привет! Я Андрей. Три года занимаюсь машинным обучением. Строю рекомендательные системы, работаю с изображениями и табличными данными. **Открыт к стажировкам и проектам в ML.**

В ML мне особенно интересно, как выбрать цель для модели. Например, если клиент регулярно открывает банковское приложение, но почти перестал платить картой, считать ли его активным? На финале **DANO** мы с командой проверили, как меняется ответ, если учитывать и частоту входов, и траты.

## Избранные проекты

### [Всероссийская олимпиада по ИИ 2026 ↗](https://github.com/AndreiGanin2910/Vseross-AI-2026-2stage-Top-1) · 1-е место на втором этапе

Дообучил DAT-2 для четырёхкратного повышения разрешения изображений. Для обнаружения торнадо объединил предсказания YOLO26s на соседних кадрах. В репозитории ещё две задачи по астрономии — планирование наблюдений и классификация переменных объектов.

`DAT-2` `YOLO26s` `CatBoost` `Monte Carlo`

### [«По страницам» ↗](https://github.com/AndreiGanin2910/Hackathon-by-pages-2-place-RecSys) · 2-е место из 300 команд

Как рекомендовать книги и сохранить разнообразие жанров? Собрал кандидатов из шести моделей коллаборативной фильтрации, добавил текстовые признаки и обучил CatBoostRanker на временных срезах. При финальной перестановке книг учёл жанры.

`ALS` `BPR` `Item2Vec` `CatBoostRanker`

### [DANO · Зарплата ушла. Что остаётся? ↗](https://github.com/AndreiGanin2910/payroll_program_analysis) · финал 2026/27

С командой «Фанаты Иркутска» изучили, что происходит после прекращения зарплатных поступлений в Т-Банк. Из 4 290 клиентов, сохранивших больше половины прежнего числа сессий, **26,2% сократили траты как минимум вдвое**.

С помощью логистической регрессии оценили вероятность сохранить активность по обоим показателям. Я предложил, кому и когда показывать виджет банка.

`Python` `pandas` `Логистическая регрессия` `Бутстреп`

[Модель и расчёты](https://github.com/AndreiGanin2910/payroll_program_analysis/blob/main/code/03_model.ipynb) · [Презентация](https://github.com/AndreiGanin2910/payroll_program_analysis/blob/main/DANO.pdf) · [Командный репозиторий](https://github.com/lve-qw/payroll_program_analysis)

### [Avito ML Cup 2026 ↗](https://github.com/AndreiGanin2910/Avito-ML-Cup-2026-RecSys) · NDCG 0,3814

Transformer сопоставляет объявления с историей пользователя (до 256 событий). Для пользователей без истории ленту ранжирует LightGBM. Один из компонентов ансамбля использует последующие показы, поэтому решение рассчитано на пакетную обработку.

`Transformer` `Cross-attention` `LightGBM` `OOF`

### [Data Fusion 2026 ↗](https://github.com/AndreiGanin2910/Data-Fusion-top-60) · топ-60, Private ROC-AUC 0,845

Оценивал интерес миллиона клиентов к 41 банковскому продукту. Для каждого продукта отдельно подбирал, как объединить прогнозы бустингов и нейросетей.

`LightGBM` `CatBoost` `PyTorch` `TabM`

### [RuCode × МТС ↗](https://github.com/AndreiGanin2910/Rucode-2026-Top_6-Task-C) · Public score 99,20

Для обнаружения синтезированной речи объединил акустические и фазовые признаки с представлениями wav2vec 2.0. Проверил модели на дикторах и способах синтеза, которых не было в обучающей выборке. Опубликовал код и веса.

`wav2vec 2.0` `SVM` `LightGBM`

### [Рекомендации университетских курсов ↗](https://github.com/AndreiGanin2910/University-Course-RecSys-top15) · pNDCG@5 0,452807

Сопоставил историю выбора студента с описаниями курсов через эмбеддинги E5. Для новых курсов без истории записей использовал содержание программы и добавления в избранное.

`E5` `Ridge` `CatBoost` `Cross-fitting`

<details>
<summary><b>Ещё четыре проекта</b> · NLP, рекомендации, аудио и аналитика</summary>

- [FAIO 2026 — отборочный этап](https://github.com/AndreiGanin2910/FAIO-2026) · определение автора оценки перевода и восстановление письменной формы текста с COMET и RuBERT.
- [Всероссийская олимпиада по ИИ 2025](https://github.com/AndreiGanin2910/Vseross-AI-2025) · пять решений для аудио, текстов, изображений и таблиц.
- [Командная задача НТО 2025](https://github.com/AndreiGanin2910/NTO-ai-2025-komand_task) · персональная подборка из 20 книг с ALS и CatBoost Ranker.
- [Анализ рынка Bybit](https://github.com/AndreiGanin2910/Market-Microstructure-Analyzer) · сбор сделок и биржевого стакана, семь графиков и автоматический отчёт.

</details>

## Соревнования и достижения

| Соревнование | Результат |
| :--- | :--- |
| Всероссийская олимпиада по искусственному интеллекту 2026 · II уровень РСОШ | **1-е место на втором этапе** |
| [FAIO 2026](https://faio.kz/) · Международная олимпиада по ИИ и ML | **Серебро · топ-10 команд финала** |
| Хакатон по рекомендательным системам «По страницам» | **2-е место из 300 команд** |
| Kaggle · CAFA 6 Protein Function Prediction | **Бронза · 115-е место из 2 259** |
| НТО · Искусственный интеллект | **Призёр** |
| Всероссийская олимпиада по искусственному интеллекту 2025 | **35-е место в финале** |
| Data Fusion Contest 2026 | **Топ-60** |

## Стек и методы

| Направление | Инструменты и методы |
| :--- | :--- |
| Рекомендательные системы | ALS, BPR, Item2Vec, learning-to-rank, Transformer, cold start, reranking |
| Компьютерное зрение | PyTorch, YOLO26s, DAT-2, SigLIP, TTA |
| Табличный ML | CatBoost, LightGBM, TabM, Optuna, отбор признаков |
| NLP и аудио | RuBERT, E5, COMET, LLM, RAG, wav2vec 2.0, XLS-R |
| Валидация | Временные и групповые разбиения, OOF, cross-fitting, анализ ошибок |
| Разработка | Python, SQL, NumPy, pandas, Polars, scikit-learn, Git, Docker, FastAPI |

[Посмотреть проекты на сайте →](https://andreiganin2910.github.io/#projects)　·　[Написать в Telegram ↗](https://t.me/Andrei_diffurs)
