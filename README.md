<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/horizontal-on-dark.svg">
    <img src="assets/horizontal-on-light.svg" alt="LEECH" width="270">
  </picture>
</p>

<p align="center"><em>Let Every English Conversation Help</em></p>

<h1 align="center">Учи английский, пока играешь</h1>

<p align="center">
  Нажми <kbd>F8</kbd> и выбери незнакомое слово в английских субтитрах.<br>
  Посмотри перевод на русский, сохрани реплику и повтори слово после игры.
</p>

<p align="center">
  <strong><a href="https://github.com/magy13323-collab/LEECH/releases/download/v0.0.1-preview.22/LEECH-Preview22-Windows-x64-r2.zip">Скачать LEECH для Windows x64 · ZIP, 58 МБ</a></strong><br>
  Preview.22 r2 · Windows 10 и 11 · <a href="https://github.com/magy13323-collab/LEECH/releases/tag/v0.0.1-preview.22">Описание выпуска</a> · <a href="https://github.com/magy13323-collab/LEECH/releases/download/v0.0.1-preview.22/LEECH-Preview22-Windows-x64-r2.zip.sha256">SHA-256</a>
</p>

<p align="center">
  <a href="docs/guide.md">Как настроить</a> · <a href="CHANGELOG.md">Что нового</a> · <a href="https://github.com/magy13323-collab/LEECH/issues/new?template=bug_report.md">Сообщить об ошибке</a>
</p>

## От реплики до карточки

![LEECH в Red Dead Redemption 2. Слово irritate выделено в субтитрах, в карточке видны перевод «раздражать», транскрипция и пояснение.](assets/screenshots/rdr2-subtitles.png)

В этой сцене из **Red Dead Redemption 2** игрок выбрал *irritate*. LEECH показал перевод фразы и выделил «раздражать». Для перевода в контексте нужен [RouterAI](docs/guide.md#перевод-всей-реплики). По умолчанию слово и реплика сохраняются в личном словаре.

| Подсказка в игре | Описание задания на карте |
| :---: | :---: |
| [![Перевод подсказки Keep your distance](assets/screenshots/rdr2-hint.png)](assets/screenshots/rdr2-hint.png) | [![Перевод задания Sadie needs to speak to you](assets/screenshots/rdr2-mission.png)](assets/screenshots/rdr2-mission.png) |

После игры открой **Слова → Повторить**. Вспомни перевод, открой ответ и оцени, насколько легко он дался. Сложные слова можно пройти ещё раз.

<details>
<summary><strong>Посмотреть карточку повторения</strong></summary>

![Повторение слова cousin с репликой из игры, переводом и тремя вариантами оценки](assets/screenshots/review.png)

</details>

## Попробуй без ключа

1. Распакуй ZIP целиком и запусти `LEECH.exe`. Установка не нужна.
2. В разделе **Слова** дождись готовности распознавания текста Windows.
3. Нажми <kbd>F8</kbd> и щёлкни по **strangers** на картинке с мостом. Нажми <kbd>Esc</kbd>, чтобы вернуться.

При первом запуске работает бесплатный словарь FreeDict. Его подсказки не сохраняются. Если ты уже включил облачный перевод, запрос на учебном примере тоже будет платным.

## Первая игра

Включи английские субтитры. В LEECH открой **Игры и приложения → Добавить**, выбери окно игры и [режим «Стоп-кадр»](docs/guide.md#режимы-игры). После нажатия <kbd>F8</kbd> на экране останется снимок, а игра и звук продолжатся.

**«Заморозка» экспериментальна.** Используй её только в одиночной игре без античита. Сначала сохрани игру. При сбое она может остаться на паузе.

## Частые вопросы

<details>
<summary><strong>Сколько стоит перевод?</strong></summary>

LEECH и встроенный словарь бесплатны. Контекстный перевод оплачивается с твоего баланса RouterAI. Ориентир для Preview.22 — от 15 до 57 ₽ за 1 000 переводов в зависимости от модели. [Сравнить модели](docs/guide.md#выбор-модели)

</details>

<details>
<summary><strong>Что работает без интернета?</strong></summary>

Распознавание текста, словарь FreeDict, повторение сохранённых слов и экспорт в TXT или CSV. Если установлен английский голос Microsoft Zira Desktop, можно слушать слова и фразы.

</details>

<details>
<summary><strong>Будет ли LEECH работать в моей игре?</strong></summary>

LEECH читает видимый текст с экрана. Попробуй оконный режим без рамки и увеличь субтитры, если буквы мелкие. Стилизованные надписи и подсказки у края экрана могут распознаваться хуже. [Что уже проверено](docs/guide.md#совместимость)

</details>

<details>
<summary><strong>Можно ли играть онлайн?</strong></summary>

Совместимость с античитами не подтверждена. Не включай заморозку в сетевых играх. Перед использованием проверь правила конкретной игры.

</details>

<details>
<summary><strong>Куда отправляются снимки экрана?</strong></summary>

Снимок обрабатывается на твоём компьютере. Если ты включишь облачный перевод, в RouterAI отправятся выбранное слово и текст контекста. [Хранение данных](docs/guide.md#данные-и-обновление)

</details>

---

[Сообщить об ошибке](https://github.com/magy13323-collab/LEECH/issues/new?template=bug_report.md) · [Открытые обращения](https://github.com/magy13323-collab/LEECH/issues)

Это страница выпусков LEECH. Исходный код приложения закрыт.
