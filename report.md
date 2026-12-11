# Практическая работа №7

**Тема:** Работа с системой контроля версий Git и сервисом GitHub
**Выполнил:** Tim
**Дата:** 11 декабря 2026 г.

## Цель работы

Освоить базовые приёмы работы с Git: создание локального репозитория,
фиксацию изменений, работу с ветками и их слияние, а также публикацию
проекта на GitHub.

## Ход работы

### 1. Установка Git

Проверена версия уже установленного Git:

```console
$ git --version
git version 2.55.0.windows.3
```

Git версии 2.55.0 установлен в системе и готов к работе. Дистрибутив для
Windows доступен на сайте [gitforwindows.org](https://gitforwindows.org/).

### 2. Создание локального репозитория

Создана папка проекта `homework-it`, и в ней инициализирован репозиторий:

```console
$ mkdir homework-it
$ cd homework-it
$ git init -b main
Initialized empty Git repository in C:/Users/Tim/Downloads/homework-it/.git/
```

Основная ветка сразу названа `main` — так принято на GitHub.

### 3. Создание файла отчёта

В корне репозитория создан файл `report.md` с титульной частью, целью
работы и описанием уже выполненных шагов.

### 4. Фиксация отчёта в Git

Отчёт добавлен в индекс и зафиксирован первым коммитом:

```console
$ git add report.md
$ git commit -m "Добавлен отчёт по практической работе №7: шаги 1-3"
[main (root-commit) ac856ab] Добавлен отчёт по практической работе №7: шаги 1-3
 1 file changed, 43 insertions(+)
 create mode 100644 report.md
```

История изменений проверена командой `git log`:

```console
$ git log --oneline
ac856ab Добавлен отчёт по практической работе №7: шаги 1-3
```

### 5. Ветка отчёта

Создана новая ветка `report-update` и выполнен переход в неё:

```console
$ git switch -c report-update
Switched to a new branch 'report-update'
```

В этой ветке отчёт дополнен описанием выполненных шагов, после чего
изменения зафиксированы отдельным коммитом:

```console
$ git add report.md
$ git commit -m "Дополнен отчёт: шаги 4-5"
[report-update] Дополнен отчёт: шаги 4-5
```

### 6. Слияние ветки отчёта с основной веткой

Ветка `report-update` влита в `main` с помощью merge:

```console
$ git switch main
$ git merge --no-ff report-update -m "Слияние ветки report-update в main"
Merge made by the 'ort' strategy.
 report.md | 37 +++++++++++++++++++++++++++++++++++++
 1 file changed, 37 insertions(+)
```

Ключ `--no-ff` сохраняет отдельный коммит слияния, поэтому в истории
видно, что изменения пришли именно из ветки:

```console
$ git log --oneline --graph --all
*   63be188 (HEAD -> main) Слияние ветки report-update в main
|\
| * f042e0f Дополнен отчёт: шаги 4-5
|/
* ac856ab Добавлен отчёт по практической работе №7: шаги 1-3
```

### 7. Публикация проекта на GitHub

Использован существующий аккаунт GitHub `grunenkovmtuci`. На GitHub создан
публичный репозиторий `homework-it`, затем локальный репозиторий связан с
удалённым и отправлен на GitHub:

```console
$ git remote add origin https://github.com/grunenkovmtuci/homework-it.git
$ git push -u origin main
To https://github.com/grunenkovmtuci/homework-it.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

Адрес репозитория: https://github.com/grunenkovmtuci/homework-it

### 8. Размещение статического сайта на GitHub

Ранее созданный статический сайт (страницы `index.html`, `photos.html`,
`audio.html`, `video.html`, стили, изображения и музыка) скопирован в
каталог `docs/` репозитория и зафиксирован коммитом:

```console
$ git add docs
$ git commit -m "Добавлен статический сайт в docs для GitHub Pages"
```

В настройках репозитория включён GitHub Pages
(Settings → Pages → Deploy from a branch → `main` → `/docs`).
Опубликованный сайт доступен по адресу:
https://grunenkovmtuci.github.io/homework-it/

**Дополнительное задание (динамический сайт).** GitHub Pages отдаёт только
статические файлы и не выполняет серверный код (PHP, запросы к базе
данных), поэтому динамический сайт целиком разместить там нельзя. На
GitHub можно хранить исходники и статическую часть, а серверную часть
(например, WordPress) нужно размещать на хостинге с поддержкой PHP и MySQL.

### 9. Завершение отчёта

Отчёт дополнен описанием всех пунктов задания и отправлен в репозиторий:

```console
$ git add report.md
$ git commit -m "Завершён отчёт: разделы 7-9"
$ git push
```

## Структура репозитория

```
homework-it/
├── report.md      — отчёт по практической работе
└── docs/          — статический сайт для GitHub Pages
    ├── index.html
    ├── photos.html
    ├── audio.html
    ├── video.html
    ├── css/
    ├── images/
    ├── music/
    └── screenshots/
```

## Выводы

В ходе практической работы освоены основные приёмы работы с Git: создание
локального репозитория, фиксация изменений, работа с ветками и слияние
изменений в основную ветку. Проект опубликован на GitHub, а ранее созданный
статический сайт размещён через GitHub Pages.
