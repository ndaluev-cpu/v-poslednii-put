# v-poslednii-put

Статический сайт ритуальной службы «В последний путь…» с добавленной страницей поиска по названиям записей. Поиск работает полностью на стороне клиента, сохраняет запрос в URL и не требует бэкенда.

> **Демо:** [https://ваш-домен-на-beget.ru/search.html](https://ваш-домен-на-beget.ru/search.html)  
> (замените ссылку на реальный адрес после деплоя)

---

## Оглавление

1. [Стек и версии](#стек-и-версии)
2. [Структура проекта](#структура-проекта)
3. [Запуск локально](#запуск-локально)
4. [Клонирование и сохранение исходной версии](#клонирование-и-сохранение-исходной-версии)
5. [Деплой на Beget](#деплой-на-beget)
6. [Внесённые изменения](#внесённые-изменения)
7. [Скриншоты](#скриншоты)
8. [Как добавить новую запись в поиск](#как-добавить-новую-запись-в-поиск)
9. [Известные ограничения](#известные-ограничения)
10. [Контакты заказчика](#контакты-заказчика)
11. [Лицензия](#лицензия)

---

## Стек и версии

- **HTML5**
- **CSS3**
- **Vanilla JavaScript (ES6+)**
- **Без сборщика** (Webpack, Vite, Parcel не используются)
- **Без Node.js и npm** — проект не требует установки зависимостей
- Поддерживаемые браузеры: последние 2 версии **Chrome, Firefox, Safari, Edge** (включая мобильные версии)

Проект состоит из статических файлов и работает без серверной части.

---

## Структура проекта

```text
v-poslednii-put/
├── index.html                  # Главная страница
├── about.html                  # О компании
├── principles.html             # Принципы работы
├── process.html                # Порядок организации
├── services.html               # Услуги (обзор)
├── service-funeral.html        # Организация похорон
├── service-cremation.html      # Организация кремации
├── service-transport.html      # Ритуальный транспорт
├── service-documents.html      # Помощь с документами
├── service-cargo.html          # Перевозка «Груз 200»
├── service-memorial.html       # Изготовление и установка памятников
├── service-farewell-hall.html  # Зал прощания
├── service-ceremony.html       # Сопровождение церемонии
├── service-floral-decoration.html # Цветочное оформление
├── service-grave-care.html     # Благоустройство места захоронения
├── service-consultation.html   # Консультация ритуального специалиста
├── service-memorial-meal.html  # Организация поминальной встречи
├── catalog.html                # Каталог товаров (обзор)
├── catalog-coffins.html        # Гробы
├── catalog-wreaths.html        # Венки и цветочные композиции
├── catalog-monuments.html      # Памятники
├── catalog-crosses.html        # Кресты
├── product-coffins-textile.html    # Гроб с текстильной отделкой
├── product-coffins-wood.html       # Деревянный гроб
├── product-coffins-polished.html   # Гроб с полированной отделкой
├── product-wreaths-classic.html    # Классический венок
├── product-wreaths-basket.html     # Цветочная корзина
├── product-wreaths-white.html      # Композиция в светлых тонах
├── product-monuments-vertical.html # Вертикальный памятник
├── product-monuments-horizontal.html # Горизонтальный памятник
├── product-monuments-memorial-set.html # Мемориальный комплект
├── product-crosses-wooden.html     # Деревянный крест
├── product-crosses-metal.html      # Металлический крест
├── product-crosses-with-plaque.html # Крест с памятной табличкой
├── prices.html                 # Цены
├── package-economy.html        # Пакет «Эконом»
├── package-standard.html       # Пакет «Стандарт»
├── package-premium.html        # Пакет «VIP»
├── info.html                   # Полезная информация
├── guide-first-conversation.html   # С чего начать разговор со специалистом
├── guide-consultation-checklist.html # Что подготовить к консультации
├── guide-choosing-services.html    # Как выбрать нужные услуги
├── guide-ceremony-plan.html        # Как составить план церемонии
├── guide-transport-planning.html   # Как спланировать транспорт
├── guide-monument-choice.html      # На что обратить внимание при выборе памятника
├── guide-flower-choice.html        # Как подобрать цветочную композицию
├── guide-budget-planning.html      # Как обсудить бюджет и смету
├── faq.html                    # Вопросы и ответы
├── sitemap.html                # Карта сайта
├── contacts.html               # Контакты
├── search.html                 # Страница поиска (новая)
├── styles.css                  # Общие стили сайта
├── script.js                   # Основной скрипт сайта
├── expanded.js                 # Дополнительные скрипты (карта сайта, фильтры каталога)
├── search.js                   # Логика поиска (новый)
├── assets/                     # Изображения и иконки
│   ├── mark.svg
│   ├── angel.avif
│   ├── about.png
│   ├── groby.jpg
│   ├── venki.jpg
│   ├── pamyatniki.jpg
│   └── kresty.jpg
└── screenshots/                # Скриншоты для README (добавляются вручную)
    ├── search-empty.png
    └── search-query.png
    Важно: при деплое необходимо сохранить структуру папок, особенно папку assets/ — иначе изображения и иконки не загрузятся.
```
## Запуск локально

Поскольку поиск использует URLSearchParams и history.replaceState, страницу нужно открывать через локальный HTTP-сервер, а не через file://.

Вариант 1 — Python (встроенный модуль)
bash
python -m http.server 8000
Затем откройте: http://localhost:8000

Вариант 2 — VS Code + Live Server
Установите расширение Live Server в VS Code.

Откройте папку проекта.

Правой кнопкой на index.html → Open with Live Server.

Вариант 3 — Node.js (если установлен)
bash
npx serve .
Требования к ОС: Windows, macOS, Linux — любой, где можно запустить локальный HTTP-сервер.
 
