# Architecture — HLD (High-Level Design)

## HLD-диаграмма

![HLD CarPick](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/Vlad2mosh/project/main/docs/hld.puml)

## Ссылка на PlantUML-скрипт
[`docs/hld.puml`](https://github.com/Vlad2mosh/project/blob/main/docs/hld.puml)

## Описание компонентов

| Компонент | Описание |
|---|---|
| **Покупатель** | Конечный пользователь — водитель, выбирающий б/у авто |
| **Разработчик** | Команда проекта (Vlad2mosh, Egor, Alexandr) |
| **Frontend (HTML/CSS)** | Статические страницы: index, catalog, compare, calculator, checklist |
| **JS-логика** | `catalog.js` (фильтры), `compare.js` (сравнение), `calculator.js` (расчёт) |
| **Данные (js/data.js)** | Массив `CARS` с 10+ моделями: характеристики, плюсы, минусы, поломки |
| **GitHub Repo** | Исходники проекта, Wiki, Issues, Projects |
| **GitHub Actions** | Автоматизация (Workflows, Pages deploy) |
| **GitHub Pages** | Хостинг статического сайта |

## Связи
- Покупатель → Frontend → JS-логика → Data.
- Разработчик → GitHub Repo → GitHub Actions → GitHub Pages.
- GitHub Pages отдаёт статику Покупателю.