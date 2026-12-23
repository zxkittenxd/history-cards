# history-cards

Тренажёр для подготовки к зачёту по истории: **Великая Отечественная и Вторая мировая война**.

Один самодостаточный HTML-файл (`index.html`), без сборки и зависимостей в репозитории — стили подтягиваются с CDN (Tailwind + шрифт Inter).

## Разделы

- 🗂 **Карточки** — переворот карточки, режим «Запомнил / Повторить», перемешивание
- ⏱ **Хронология** — расстановка событий в правильном порядке (drag & drop)
- 📖 **Конспект и шпаргалка**
- 📝 **Мини-тест**

## Онлайн

https://zxkittenxd.github.io/history-cards/

Сайт публикуется через GitHub Pages (`Deploy from a branch`, ветка `main`, корень репозитория).

## Локально

Просто открыть `index.html` в браузере, либо:

```bash
python3 -m http.server 8000
# → http://localhost:8000
```

## Как обновить

```bash
git clone https://github.com/zxkittenxd/history-cards.git
# заменить index.html
git add index.html && git commit -m "update" && git push
```

Публикация занимает ~30–60 секунд после пуша.
