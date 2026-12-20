# Портфолио Юлии Матовкиной

Статический сайт без сборки: открывается как есть.

## Публикация на GitHub Pages

1. Создайте репозиторий на GitHub и загрузите в него содержимое этого архива (файл index.html должен лежать в корне репозитория).
2. Settings → Pages → Source: Deploy from a branch → Branch: main, папка / (root).
3. Через минуту сайт откроется по адресу https://<логин>.github.io/<репозиторий>/

## Ссылки на языки

- Русская версия: /?lang=ru
- Английская версия: /?lang=en
- Кейс: /cases/pignus.html?lang=en

## Структура

- index.html: главная
- cases/: страницы кейсов (BeSmart, Mentorium, Pignus, SmartCity, Tours, Vivi)
- assets/: изображения, иконки, резюме (cv.pdf)

## Что ещё добавить

- assets/cv-en.pdf (английское резюме) и убрать правило html[lang=en] .btn--cv{display:none} в index.html
- assets/certs/cert1.pdf … cert4.pdf, фото в блоке «Обо мне»
- ссылка на прототип SmartCity работает, если в Figma у файла включён доступ по ссылке
