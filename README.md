# Заклевало - бесплатный HTML-виджет прогноза клёва рыбы

Лёгкий встраиваемый `iframe`-виджет прогноза клёва и погоды для рыбалки по любому из **500 городов России** от сервиса [Заклевало](https://zaklevalo.ru/).

- Без рекламы, всплывающих окон и ключей API
- Адаптивная вёрстка под телефоны и десктоп
- Светлая и тёмная темы оформления
- Обновляется автоматически 3 раза в сутки (давление, ветер, температура воздуха и воды, паводок, сезонность)

## Быстрый старт

Подобрать город, формат и скопировать готовый код за 30 секунд можно в конструкторе:
**[https://zaklevalo.ru/vidzhet/](https://zaklevalo.ru/vidzhet/)**

### 1. Компактный виджет (300×130)

```html
<iframe src="https://zaklevalo.ru/widget.html?city=moskva&size=compact&theme=light"
        width="300" height="130" frameborder="0" loading="lazy"
        title="Прогноз клёва рыбы - Заклевало"></iframe>
```

### 2. Прогноз на 3 дня (320×220, тёмная тема)

```html
<iframe src="https://zaklevalo.ru/widget.html?city=tyumen&size=3days&theme=dark"
        width="320" height="220" frameborder="0" loading="lazy"
        title="Прогноз клёва рыбы на 3 дня - Заклевало"></iframe>
```

### 3. Горизонтальный баннер (728×90)

```html
<iframe src="https://zaklevalo.ru/widget.html?city=omsk&size=wide&theme=light"
        width="728" height="90" frameborder="0" loading="lazy"
        title="Прогноз клёва рыбы - Заклевало"></iframe>
```

## Параметры URL

| Параметр | Значения | Описание |
|----------|----------|----------|
| `city` | slug города (`moskva`, `tyumen`, `omsk`, `kazan`, …) | Любой из 500 городов в каталоге [zaklevalo.ru/prognoz/](https://zaklevalo.ru/prognoz/) |
| `size` | `compact` · `3days` · `wide` | Формат виджета (`300×130`, `320×220`, `728×90`) |
| `theme` | `light` · `dark` | Светлая или тёмная тема |

## Разделы сервиса Заклевало

- [Прогноз клёва по 500 городам РФ](https://zaklevalo.ru/prognoz/)
- [Прогноз по произвольной точке на карте](https://zaklevalo.ru/tochka/)
- [Карта толщины льда и замеры рыбаков](https://zaklevalo.ru/lyod/)
- [Нерестовые запреты и зимовальные ямы 2027 (71 регион)](https://zaklevalo.ru/zaprety/)
- [Каталог 104 рек, озёр и водохранилищ](https://zaklevalo.ru/reki/)
- [Методика расчёта прогноза](https://zaklevalo.ru/kak-schitaem/)

## Лицензия

MIT
