# Портфолио · Денис Лекомцев

Маркетинговый / продуктовый аналитик.
Сайт: **https://denislp88.github.io/analytics/**
Репозиторий: `denislp88/analytics`

## Состав

| Файл | Что это |
|---|---|
| `_quarto.yml` | конфиг сайта: навигация, тема, адрес |
| `styles.scss` | оформление: первый экран, метрики, карточки |
| `index.qmd` | главная: позиционирование, метрики, карточки кейсов |
| `about.qmd` | обо мне, опыт, «почему из маркетинга в аналитику» |
| `cases/case-01-funnel.qmd` | сквозная аналитика: лиды → прибыль |
| `cases/case-02-retention.qmd` | когорты, retention, LTV (SQL + Python) |
| `cases/case-03-assortment.qmd` | ABC-XYZ ассортимент (Python) |
| `cases/case-04-abtest.qmd` | A/B-тест и мощность выборки (Python) |
| `cases/case-05-retail-bi.qmd` | BI-панель сети магазинов: один HTML и автопроверка качества данных |
| `cases/case-06-tinvest-report.qmd` | отчёт по портфелю Т-Инвестиций через read-only API (Qwen-агент) |
| `requirements.txt` | Python-пакеты для сборки |
| `.github/workflows/publish.yml` | сборка и деплой на GitHub Pages |

## Как это работает

Push в `main` → Actions ставит Quarto и Python → `quarto render` → папка `_site`
публикуется на GitHub Pages. Ничего вручную собирать не нужно.

В настройках репозитория один раз выставьте:
**Settings → Pages → Build and deployment → Source = GitHub Actions**.
Ветку `gh-pages` выбирать не надо — сайт публикуется напрямую из Actions.
Пока стоит «Deploy from a branch», сайт показывает файлы из корня репозитория,
а не собранный Quarto-сайт.

## Загрузка через браузер (без git)

1. Распакуйте архив.
2. На GitHub откройте репозиторий `analytics` → **Add file → Upload files**.
3. Перетащите **содержимое** папки: `_quarto.yml`, `styles.scss`, `index.qmd`,
   `about.qmd`, `requirements.txt`, `.gitignore` и папку `cases` целиком.
4. **Commit changes**.
5. Отдельно создайте workflow: **Add file → Create new file**, в поле имени
   введите полный путь `.github/workflows/publish.yml`, вставьте содержимое
   одноимённого файла из архива, Commit.

## Что менять в первую очередь

- **Кейсы.** Тексты написаны по вашей реальной работе, но их стоит уточнить:
  цифры, названия каналов, детали. Всё, что в блоках «Результат», должно быть правдой —
  это первое, о чём спросят на собеседовании.
- **Главная.** Метрики в плашках — из резюме. Если поменяете, это одна правка в `index.qmd`.
- **Скриншоты дашбордов.** Кейс 01 выиграет от картинки Power BI. Положите файл
  в `cases/` или корень и вставьте `![Подпись](имя-файла.png)` — предварительно
  замажьте названия салонов и суммы.

## Локальный предпросмотр (по желанию)

```bash
pip install -r requirements.txt
quarto preview     # живой предпросмотр
quarto render      # сборка в _site/
```

## Если репозиторий переименуете

Адрес сайта задаётся одной строкой в `_quarto.yml`:

```yaml
site-url: "https://denislp88.github.io/analytics"
```

Поменяли имя репозитория — поменяйте и здесь, иначе отвалится вёрстка
и все внутренние ссылки.
