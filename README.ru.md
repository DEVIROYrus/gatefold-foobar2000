<p align="center">
  <img src="docs/media/logo.svg" width="112" alt="Gatefold">
</p>

<h1 align="center">Gatefold</h1>

<p align="center">Современный полнофункциональный интерфейс для foobar2000, который принимает цвета играющего альбома.</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/версия-2.0-e5484d?style=flat-square" alt="Версия 2.0"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3b82f6?style=flat-square" alt="Windows 10 и 11">
  <img src="https://img.shields.io/badge/foobar2000-2.x%20x64-8b5cf6?style=flat-square" alt="foobar2000 2.x, 64 бита">
  <img src="https://img.shields.io/badge/цена-бесплатно-22c55e?style=flat-square" alt="Бесплатно">
  <img src="https://img.shields.io/badge/языки-RU%20%C2%B7%20EN%20%C2%B7%20DE%20%C2%B7%20ES%20%C2%B7%20ZH-64748b?style=flat-square" alt="Русский, английский, немецкий, испанский, китайский">
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Скачать%20для%20Windows-Gatefold%202.0-e5484d?style=for-the-badge&logo=windows&logoColor=white" alt="Скачать Gatefold для Windows" height="40"></a>
</p>

<p align="center">
  <sub><a href="#-главное">Главное</a> · <a href="#-установка">Установка</a> · <a href="README.md">Read in English</a></sub>
</p>

<br>

<p align="center">
  <a href="docs/media/demo.mp4"><img src="docs/media/demo.webp" width="100%" alt="Gatefold в движении"></a>
</p>
<p align="center"><sub>▶ Нажмите, чтобы открыть видео целиком</sub></p>

## ✨ Главное

- Отдельный компонент foobar2000
- Интерфейс принимает цвета играющего альбома
- Полные дискографии исполнителей
- Любой альбом можно включить через YouTube
- Умный поиск, прощающий опечатки
- Встроенный графический и параметрический эквалайзер с настройкой под 4800+ моделей наушников
- Выравнивание громкости по EBU R128
- Синхронные тексты песен с ИИ-переводом под каждой строкой
- Миксы дня по звучанию вашей музыки
- Умные плейлисты без языка запросов
- История прослушиваний и «Ваш год в музыке», скробблинг и счётчики Last.fm
- Тёмная и светлая темы
- Полный экран, мини-плеер, трей и кнопки на панели задач
- Русский, English, Deutsch, Español, Français, Português (Brasil), 日本語, 简体中文, 繁體中文
- Открывается меньше чем за секунду, почти не нагружает процессор
- Бесплатно, без аккаунта и телеметрии

## 🖼 Скриншоты

<table>
<tr>
<td width="50%"><img src="docs/media/now.webp" alt="Сейчас играет"><p align="center"><b>Сейчас играет</b></p></td>
<td width="50%"><img src="docs/media/home.webp" alt="Главная"><p align="center"><b>Главная</b></p></td>
</tr>
<tr>
<td width="50%"><img src="docs/media/search.webp" alt="Поиск"><p align="center"><b>Поиск</b></p></td>
<td width="50%"><img src="docs/media/artist.webp" alt="Исполнитель"><p align="center"><b>Исполнитель</b></p></td>
</tr>
<tr>
<td width="50%"><img src="docs/media/album.webp" alt="Альбом"><p align="center"><b>Альбом</b></p></td>
<td width="50%"><img src="docs/media/equalizer.webp" alt="Эквалайзер"><p align="center"><b>Эквалайзер</b></p></td>
</tr>
<tr>
<td width="50%"><img src="docs/media/light.webp" alt="Светлая тема"><p align="center"><b>Светлая тема</b></p></td>
<td width="50%"><img src="docs/media/fullscreen.webp" alt="Полный экран"><p align="center"><b>Полный экран</b></p></td>
</tr>
</table>

## 📥 Установка

**Установщик (рекомендуется):** скачайте `Gatefold-Setup` из [последнего релиза](../../releases/latest) и запустите. Если foobar2000 нет, он установится тоже, и сразу откроется в Gatefold.

**Если foobar2000 уже есть:** скачайте файл `.fb2k-component` и откройте его двойным щелчком (или в foobar2000: **Preferences → Components → Install…**), затем выберите **Gatefold**, когда foobar2000 предложит новый интерфейс.

**С Gatefold 1.x:** нажмите в нём **«Обновить сейчас»**, затем **«Установить Gatefold 2.0»**.

<sub>У установщика пока нет цифровой подписи, поэтому Windows SmartScreen может предупредить при первом запуске: **«Подробнее» → «Выполнить в любом случае»**.</sub>

<details>
<summary><b>Требования</b></summary>

| | |
|---|---|
| Windows | 10 или 11, 64 бита |
| foobar2000 | 2.x, 64 бита |
| WebView2 Runtime | встроен в Windows 11; в Windows 10 приходит с Microsoft Edge |
| Необязательно | `foo_playcount` (счётчики прослушиваний foobar2000) |

</details>

<details>
<summary><b>Приватность</b>: без телеметрии и аккаунтов</summary>

Каждый сетевой запрос относится к функции, которую видно и можно выключить, и все они идут через foobar2000.

| Функция | Куда | Когда |
|---|---|---|
| Обложки | iTunes, Deezer, MusicBrainz / Cover Art Archive | Альбомы без обложки (можно выключить) |
| Фото и биографии исполнителей | Deezer, MusicBrainz, Wikidata, Википедия | Экран «Исполнители» (можно выключить) |
| Дискографии | MusicBrainz, при необходимости Deezer и Apple Music | Страница исполнителя (можно выключить) |
| Радио и «Похожие» | Deezer, MusicBrainz, ListenBrainz | Только когда вы их включаете |
| Тексты песен | LRCLIB; если там нет текста со временем — запасные: Musixmatch, NetEase, QQ Music, Kugou, затем lyrics.ovh | Треки без текста в тегах или файлах (запасные источники можно выключить) |
| Перевод текстов | Google Gemini, OpenAI или OpenRouter, с вашим ключом | Только когда вы его включаете |
| Счётчики прослушиваний | Last.fm (ваши скробблы), с вашим ключом API | Только когда указаны ключ и имя пользователя |
| Скробблинг | Last.fm (что вы слушаете), с вашим ключом API | Только когда аккаунт подключён и отправка включена |
| YouTube | youtube-nocookie.com | Только на экране YouTube |
| Обновления | api.github.com, github.com | Раз в 12 часов (можно выключить) |
| Профили наушников для эквалайзера | этот репозиторий (через jsDelivr или GitHub) | Когда вы выбираете наушники |
| Словарь ромадзи | jsDelivr или unpkg | Один раз, при включении ромадзи |
| Автотеги | MusicBrainz, AcoustID | Только когда вы проверяете теги альбома |
| Анализ звука | этот репозиторий | Один раз, при включении. Сам анализ не покидает ваш компьютер |

**Неофициальные источники:** тексты из Musixmatch, NetEase, QQ Music и Kugou (только как запасные, если не включить их отдельно), а также поиск YouTube без ключа (по умолчанию выключен). Они используют закрытые интерфейсы, могут перестать работать в любой момент и могут нарушать условия этих сервисов. Тексты и обложки — только для личного использования.

</details>

<details>
<summary><b>Сочетания клавиш</b></summary>

| Клавиши | Действие |
|---|---|
| Пробел | Играть / пауза |
| ← / → | Перемотка ±5 с (Ctrl: ±30 с) |
| Shift + ← / → | Предыдущий / следующий трек |
| ↑ / ↓ · M | Громкость ±5 · без звука |
| Ctrl+K | Поиск по всему: экраны, команды, альбомы, исполнители, треки |
| L | Нравится |
| Alt+1…8 | Переключение экранов |
| Alt+← / → | Назад / вперёд |
| F11 · F | Полный экран · Canvas |
| Ctrl+P | Настройки foobar2000 |

В списках: Shift/Ctrl+щелчок, Ctrl+A, Delete, Ctrl+Z / Ctrl+Y, Alt+↑/↓, Enter, Esc.

</details>

<details>
<summary><b>Лицензия</b></summary>

Gatefold 2.0 можно бесплатно использовать дома и на работе по [лицензионному соглашению Gatefold](EULA.ru.md) (основной текст — [на английском](EULA.md)). Официальный пакет можно свободно передавать как есть. Исходный код Gatefold 1.x в этом репозитории остаётся под [лицензией MIT](LICENSE). Сторонние компоненты — под своими лицензиями ([THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)).

foobar2000 — бесплатная программа Петра Павловского. Gatefold — независимый проект, не связанный с foobar2000. Обложки альбомов на снимках принадлежат их правообладателям.

</details>

<p align="center"><br><img src="docs/media/logo.svg" width="36" alt=""><br><sub>Для тех, у кого всё ещё есть своя музыкальная коллекция.</sub></p>
