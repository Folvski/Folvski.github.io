# Портфолио — Нестеренко Иван

Личный сайт: дизайн, вёрстка, разработка. Чистые HTML, CSS и JS без сборщика
и без зависимостей — открыл файл, поправил, обновил страницу.

**Живой сайт:** https://folvski.github.io
## Структура

```
Site/
├─ index.html                 Главная
├─ 404.html                   Страница ошибки. Ищется строго в корне сайта
├─ pages/
│  ├─ about.html              Обо мне
│  ├─ projects.html           Работы
│  ├─ cv.html                 Резюме
│  ├─ case.html               Кейс (Merra Immobiliare)
│  └─ 404.html                Заглушка «кейс в разработке» — это не ошибка адреса
│
├─ views/                     HTML-партиалы, подключаются через data-include
│  ├─ layout/
│  │  ├─ header.html          Шапка: пилюля-меню и бургер
│  │  └─ footer.html          Подвал и кнопка «наверх»
│  └─ sections/
│     ├─ projects.html        «Избранные работы» на главной
│     ├─ projects-sites.html  Разделы страницы «Работы»
│     ├─ projects-uiux.html
│     ├─ projects-branding.html
│     ├─ projects-graphics.html
│     ├─ projects-lab.html
│     ├─ design.html          «Дизайн»
│     ├─ how-i-work.html      «Как я работаю»
│     ├─ what-can-i-do.html   «Что я умею» и стек
│     └─ contacts.html        «Открыт к сотрудничеству»
│
└─ assets/
   ├─ css/
   │  ├─ main.css             Единственная точка входа, собирает всё через @import
   │  ├─ base/                tokens, reset, typography, layout, utilities
   │  ├─ components/          Кнопка, бейдж, чип, карточка, шапка, курсор, шторка…
   │  └─ sections/            Стили конкретных секций
   │
   ├─ js/
   │  ├─ main.js              Точка входа: порядок запуска контроллеров
   │  ├─ core/                include.js (партиалы), dom.js (хелперы)
   │  ├─ controllers/         Поведение, по файлу на задачу
   │  └─ data/site.js         Контакты и навигация
   │
   ├─ img/                    hero / projects / badges / icons / skills / photo / contacts
   └─ fonts/                  На случай локального Inter вместо Google Fonts
```

## Контроллеры

Каждый отвечает ровно за одно. Подключаются в `main.js`, **порядок важен**:
партиалы подставляются первыми, иначе контроллерам нечего искать в DOM.

| Файл | Что делает |
| --- | --- |
| `menu.js` | Бургер и подсветка текущей страницы |
| `reveal.js` | Появление блоков при прокрутке (`data-reveal`, `data-appear`) |
| `contacts.js` | Собирает карточки контактов из `data/site.js` |
| `pack.js` | Укладывает пилюли со стеком плотнее обычного переноса |
| `shine.js` | Блик, ползущий по обводке пилюль одна за другой |
| `works-nav.js` | Строка разделов на «Работах»: подсветка и сворачивание в стопку |
| `smooth-scroll.js` | Плавная прокрутка колесом |
| `anchors.js` | Переходы по якорям с учётом высоты шапки |
| `page-fade.js` | Переход между страницами через чёрный |
| `to-top.js` | Кнопка «наверх» |
| `cursor.js` | Свой курсор — стеклянный кружок вместо стрелки |



