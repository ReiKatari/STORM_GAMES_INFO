<p align="center">
  <img src="logo.png" alt="STORM GAMES INFO" width="128" height="128"/>
</p>

<h1 align="center">STORM GAMES INFO</h1>

<p align="center">
  <img src="https://img.shields.io/badge/%D0%AF%D0%B7%D1%8B%D0%BA-Python-3b82f6?style=for-the-badge&logo=python&logoColor=white" alt="Язык Python"/>
  <img src="https://img.shields.io/badge/%D0%98%D0%BD%D1%82%D0%B5%D1%80%D1%84%D0%B5%D0%B9%D1%81-PyQt6-10b981?style=for-the-badge" alt="Интерфейс PyQt6"/>
  <img src="https://img.shields.io/badge/API-IGDB_%7C_MobyGames_%7C_RA-8b5cf6?style=for-the-badge" alt="API IGDB | MobyGames | RA"/>
  <img src="https://img.shields.io/badge/%D0%9A%D1%8D%D1%88-%D0%9B%D0%BE%D0%BA%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE%D0%B5_%D1%85%D1%80%D0%B0%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5-06b6d4?style=for-the-badge" alt="Кэш Локальное хранение"/>
  <img src="https://img.shields.io/badge/%D0%AD%D0%BA%D1%81%D0%BF%D0%BE%D1%80%D1%82-XLSX_%28openpyxl%29-f59e0b?style=for-the-badge" alt="Экспорт XLSX (openpyxl)"/>
  <img src="https://img.shields.io/badge/%D0%9F%D0%BB%D0%B0%D1%82%D1%84%D0%BE%D1%80%D0%BC%D0%B0-Windows_10_%2F_11-6366f1?style=for-the-badge" alt="Платформа Windows 10 / 11"/>
</p>

## Описание

**STORM GAMES INFO** - десктопный информационный хаб и агрегатор метаданных видеоигр на Python и PyQt6, объединяющий данные из IGDB, MobyGames и RetroAchievements. Приложение автоматически собирает описания, жанры, рейтинги, обложки высокой четкости, скриншоты и сведения о достижениях, сохраняет их в локальном кэше для быстрой офлайн-работы и позволяет экспортировать собранный каталог коллекции в таблицы Excel (XLSX).

## Происхождение и форки

Оригинальная разработка в составе экосистемы STORM SOFT, созданная на Python и PyQt6 для централизованного сбора, локального кэширования и каталогизации метаданных видеоигр из открытых игровых баз данных.

## Описание технологического стека

- **Язык и среда выполнения**: Python с поддержкой быстрого запуска через `run.bat` и конфигурацией в `settings.json`.
- **Графический интерфейс**: десктопное приложение на фреймворке PyQt6.
- **Сетевое взаимодействие**: асинхронные и синхронные HTTP-запросы через `aiohttp` и `requests`.
- **Источники метаданных**: специализированные клиенты `igdb_api.py` (IGDB), `mobygames_api.py` (MobyGames) и `retroachievements_api.py` (RetroAchievements).
- **Кэш и экспорт данных**: менеджер локального кэша `cache_manager.py` и генерация отчетов Excel (XLSX) через `openpyxl`.

## Ключевые возможности

- **Мультиисточниковый сбор метаданных**: поиск и объединение информации об играх, обложек, скриншотов, жанров, платформ, дат релиза и рейтингов через модули igdb_api.py, mobygames_api.py и retroachievements_api.py.
- **Интеграция с RetroAchievements**: загрузка данных о поддержке достижений и связанных метаданных для классических и ретро-платформ.
- **Локальный офлайн-кэш**: сохранение полученных ответов API и медиа-материалов через cache_manager.py для мгновенного повторного доступа без лишних сетевых запросов.
- **Асинхронная загрузка без зависаний**: параллельное выполнение сетевых запросов на базе aiohttp и requests с отзывчивым интерфейсом на PyQt6.
- **Экспорт каталога в Excel**: формирование структурированных отчетов и списков игровой коллекции в формате XLSX с помощью openpyxl.
- **Гибкая конфигурация**: централизованное управление ключами доступа и настройками через config.py и settings.json (с шаблоном settings.example.json).

## Поддерживаемые платформы и форматы

- **Операционные системы**: Windows 10 и Windows 11 (x64, ARM64), а также запуск из исходного кода в окружениях с поддержкой Python и PyQt6.
- **Способы запуска**: пакетный файл `run.bat` для Windows или прямой запуск скрипта `stormgamesinfo.py`.

## Установка и запуск

- **Готовая сборка (Releases)**: при публикации бинарного релиза скачайте инсталлятор Setup.exe или архив Portable.zip из раздела Releases на GitHub и запустите приложение.
- **Установка из исходного кода**: клонируйте репозиторий и установите зависимости командой `pip install -r requirements.txt`.
- **Настройка доступа к API**: скопируйте `settings.example.json` в `settings.json` и заполните ключи для IGDB, MobyGames и RetroAchievements.
- **Запуск приложения**: выполните `run.bat` в Windows или запустите `python stormgamesinfo.py`.

## Благодарности

- **Игровые базы данных и API**: команды IGDB (Twitch / Amazon), MobyGames и RetroAchievements за предоставление структурированных каталогов метаданных, обложек, скриншотов и достижений.
- **Технологии и библиотеки**: авторы и мейнтейнеры Python, PyQt6, aiohttp, requests и openpyxl.
- **Форматы и сервисы**: стандарты обмена данными REST/JSON и табличный формат OpenXML (XLSX).
- **Дизайн-система и экосистема**: экосистема приложений STORM SOFT и стандарты оформления STORM.

## Локализация и описание на 16 языках

<details>
<summary><strong>Deutsch</strong></summary>

<div>

****STORM GAMES INFO** - Desktop-Aggregator fuer Spiele-Metadaten, Cover und Erfolge mit Offline-Cache und Excel-Export.**

- Automatische Erfassung von Spielbeschreibungen, Covern, Screenshots, Genres und Bewertungen ueber IGDB, MobyGames und RetroAchievements.
- Abruf von Retro-Erfolgsdaten durch direkte Integration der RetroAchievements API.
- Lokaler Offline-Cache ueber cache_manager.py fuer schnellen Zugriff ohne erneute Netzwerkanfragen.
- Export der gepflegten Spielesammlung in strukturierte Excel-Tabellen (XLSX) mit openpyxl.
- Asynchrone Datenabfragen per aiohttp und requests in einer uebersichtlichen PyQt6-Desktop-Oberflaeche.

Installieren Sie die Abhaengigkeiten mit `pip install -r requirements.txt`, kopieren Sie `settings.example.json` nach `settings.json` und starten Sie `run.bat` oder `python stormgamesinfo.py` (oder nutzen Sie Setup.exe / Portable.zip aus Releases).

</div>

</details>

<details>
<summary><strong>English</strong></summary>

<div>

****STORM GAMES INFO** - Desktop game metadata, artwork, and achievement aggregator with local caching and Excel export.**

- Multi-source metadata fetching for descriptions, covers, screenshots, genres, and ratings via IGDB, MobyGames, and RetroAchievements.
- RetroAchievements integration for tracking classic game achievement support and related metadata.
- Local offline caching through cache_manager.py for instant browsing and reduced repeat API calls.
- Asynchronous network requests with aiohttp and requests paired with a responsive PyQt6 desktop interface.
- Structured game collection export to Excel (XLSX) spreadsheets powered by openpyxl.

Install dependencies with `pip install -r requirements.txt`, copy `settings.example.json` to `settings.json`, and launch `run.bat` or `python stormgamesinfo.py` (or grab Setup.exe / Portable.zip from Releases).

</div>

</details>

<details>
<summary><strong>Español</strong></summary>

<div>

****STORM GAMES INFO** - Agregador de metadatos, portadas y logros de videojuegos para escritorio con cache local y exportacion a Excel.**

- Recopilacion automatica de descripciones, portadas, capturas, generos y puntuaciones mediante IGDB, MobyGames y RetroAchievements.
- Integracion con RetroAchievements para consultar logros clasicos y metadatos asociados.
- Cache local sin conexion mediante cache_manager.py para acceso instantaneo sin repetir peticiones.
- Exportacion del catalogo de juegos a hojas de calculo Excel (XLSX) con openpyxl.
- Interfaz de escritorio agil en Python y PyQt6 con solicitudes asincronas mediante aiohttp y requests.

Instala las dependencias con `pip install -r requirements.txt`, copia `settings.example.json` a `settings.json` y ejecuta `run.bat` o `python stormgamesinfo.py` (o descarga Setup.exe / Portable.zip en Releases).

</div>

</details>

<details>
<summary><strong>Français</strong></summary>

<div>

****STORM GAMES INFO** - Agregateur bureautique de metadonnees, jaquettes et succes de jeux video avec cache local et export Excel.**

- Collecte automatisee des descriptions, jaquettes, captures, genres et notes via IGDB, MobyGames et RetroAchievements.
- Integration RetroAchievements pour recuperer les succes retro et leurs metadonnees associees.
- Cache local hors ligne via cache_manager.py pour une consultation rapide sans requetes reseau repetees.
- Exportation de la ludotheque vers des classeurs Excel (XLSX) grace a openpyxl.
- Interface bureau fluide en Python et PyQt6 alimentee par des requetes asynchrones aiohttp et requests.

Installez les dependances avec `pip install -r requirements.txt`, copiez `settings.example.json` vers `settings.json` et lancez `run.bat` ou `python stormgamesinfo.py` (ou telechargez Setup.exe / Portable.zip dans Releases).

</div>

</details>

<details>
<summary><strong>Italiano</strong></summary>

<div>

****STORM GAMES INFO** - Aggregatore desktop di metadati, copertine e obiettivi per videogiochi con cache locale ed export Excel.**

- Raccolta automatica di descrizioni, copertine, schermate, generi e valutazioni tramite IGDB, MobyGames e RetroAchievements.
- Integrazione con RetroAchievements per consultare obiettivi retro e metadati collegati.
- Cache locale offline tramite cache_manager.py per accesso rapido senza ripetere le chiamate API.
- Esportazione del catalogo giochi in fogli di calcolo Excel (XLSX) con openpyxl.
- Interfaccia desktop reattiva in Python e PyQt6 con richieste asincrone basate su aiohttp e requests.

Installa le dipendenze con `pip install -r requirements.txt`, copia `settings.example.json` in `settings.json` e avvia `run.bat` o `python stormgamesinfo.py` (oppure usa Setup.exe / Portable.zip da Releases).

</div>

</details>

<details>
<summary><strong>Português (Brasil)</strong></summary>

<div>

****STORM GAMES INFO** - Agregador desktop de metadados, capas e conquistas de jogos com cache local e exportacao para Excel.**

- Coleta automatica de descricoes, capas, capturas, generos e avaliacoes via IGDB, MobyGames e RetroAchievements.
- Integracao com RetroAchievements para consultar conquistas retro e metadados relacionados.
- Cache local offline com cache_manager.py para acesso rapido sem repetir chamadas de rede.
- Exportacao do catalogo de jogos para planilhas Excel (XLSX) utilizando openpyxl.
- Interface desktop responsiva em Python e PyQt6 com requisicoes assincronas via aiohttp e requests.

Instale as dependencias com `pip install -r requirements.txt`, copie `settings.example.json` para `settings.json` e execute `run.bat` ou `python stormgamesinfo.py` (ou baixe Setup.exe / Portable.zip em Releases).

</div>

</details>

<details>
<summary><strong>Tiếng Việt</strong></summary>

<div>

****STORM GAMES INFO** - Cong cu desktop tong hop metadata, anh bia va thanh tuu game voi bo nho dem cuc bo va xuat Excel.**

- Thu thap tu dong mo ta, anh bia, anh chup man hinh, the loai va danh gia tu IGDB, MobyGames va RetroAchievements.
- Tich hop RetroAchievements de theo doi thong tin thanh tuu cho cac tua game co dien.
- Bo nho dem cuc bo qua cache_manager.py giup truy cap nhanh ngoai tuyen va han che goi lai API.
- Xuat danh muc bo suu tap tro choi sang bang tinh Excel (XLSX) bang openpyxl.
- Giao dien desktop Python va PyQt6 muot ma ket hop tai du lieu bat dong bo qua aiohttp va requests.

Cai dat thu vien bang `pip install -r requirements.txt`, sao chep `settings.example.json` thanh `settings.json` roi chay `run.bat` hoac `python stormgamesinfo.py` (hoac dung Setup.exe / Portable.zip trong Releases).

</div>

</details>

<details>
<summary><strong>Беларуская</strong></summary>

<div>

****STORM GAMES INFO** - дэсктопны агрэгатар гульнявых метаданых, вокладак і дасягненняў з лакальным кэшам і экспартам у Excel.**

- Аўтаматычны збор апісанняў, вокладак, скрыншотаў, жанраў і рэйтынгаў праз IGDB, MobyGames і RetroAchievements.
- Падтрымка звестак пра дасягненні рэтра-гульняў дзякуючы інтэграцыі з RetroAchievements.
- Лакальны афлайн-кэш у cache_manager.py для хуткага прагляду без паўторных сеткавых запытаў.
- Экспарт сабранага каталога калекцыі ў табліцы Excel (XLSX) сродкамі openpyxl.
- Асінхронная загрузка даных на базе aiohttp і спагадны інтэрфейс на Python і PyQt6.

Усталюйце залежнасці праз `pip install -r requirements.txt`, наладзьце `settings.json` па прыкладзе `settings.example.json` і запусціце `run.bat` або `python stormgamesinfo.py` (альбо Setup.exe / Portable.zip з Releases).

</div>

</details>

<details>
<summary><strong>Русский</strong></summary>

<div>

****STORM GAMES INFO** - десктопный агрегатор метаданных, обложек и достижений видеоигр с локальным кэшем и экспортом в Excel.**

- Автоматический сбор описаний, обложек, скриншотов, жанров и рейтингов через IGDB, MobyGames и RetroAchievements.
- Интеграция с RetroAchievements для получения сведений о достижениях ретро-игр.
- Локальный офлайн-кэш через cache_manager.py для быстрого доступа без повторных запросов к API.
- Асинхронные сетевые запросы на базе aiohttp и requests в отзывчивом интерфейсе PyQt6.
- Экспорт каталога коллекции в таблицы Excel (XLSX) с помощью openpyxl.

Установите зависимости через `pip install -r requirements.txt`, настройте `settings.json` по шаблону `settings.example.json` и запустите `run.bat` или `python stormgamesinfo.py` (либо используйте Setup.exe / Portable.zip из Releases).

</div>

</details>

<details>
<summary><strong>Українська</strong></summary>

<div>

****STORM GAMES INFO** - десктопний агрегатор ігрових метаданих, обкладинок і досягнень із локальним кешем та експортом в Excel.**

- Автоматичний збір описів, обкладинок, скріншотів, жанрів і рейтингів через IGDB, MobyGames та RetroAchievements.
- Інтеграція з RetroAchievements для перегляду відомостей про досягнення ретро-ігор.
- Локальний офлайн-кеш через cache_manager.py для швидкого доступу без зайвих запитів до API.
- Експорт зібраного каталогу ігор у таблиці Excel (XLSX) за допомогою openpyxl.
- Асинхронне завантаження даних на базі aiohttp та requests у зручному інтерфейсі Python і PyQt6.

Встановіть залежності через `pip install -r requirements.txt`, налаштуйте `settings.json` за зразком `settings.example.json` і запустіть `run.bat` або `python stormgamesinfo.py` (або скористайтеся Setup.exe / Portable.zip із Releases).

</div>

</details>

<details>
<summary><strong>اردو</strong></summary>

<div dir="rtl">

****STORM GAMES INFO** - مقامی کیش اور Excel ایکسپورٹ کے ساتھ IGDB، MobyGames اور RetroAchievements گیم میٹاڈیٹا ایگریگیٹر۔**

- IGDB، MobyGames اور RetroAchievements کے ذریعے گیمز کی تفصیلات، کورز، اسکرین شاٹس اور ریٹنگز کا خودکار حصول۔
- ریٹرو گیمز کی کامیابیوں اور متعلقہ میٹاڈیٹا کے لیے RetroAchievements API انضمام۔
- انٹرنیٹ کے بغیر فوری رسائی کے لیے cache_manager.py کے ذریعے مقامی آف لائن کیشنگ۔
- openpyxl کی مدد سے گیم کلیکشن کو Excel (XLSX) فائل میں ایکسپورٹ کرنے کی سہولت۔
- Python، PyQt6 اور aiohttp / requests پر مبنی تیز اور ہموار ڈیسک ٹاپ انٹرفیس۔

`pip install -r requirements.txt` سے انحصارات انسٹال کریں، `settings.example.json` کو `settings.json` میں کاپی کریں اور `run.bat` یا `python stormgamesinfo.py` چلائیں (یا Releases سے Setup.exe / Portable.zip استعمال کریں)۔

</div>

</details>

<details>
<summary><strong>العربية</strong></summary>

<div dir="rtl">

****STORM GAMES INFO** - مجمع بيانات الألعاب والأغلفة والإنجازات على سطح المكتب مع ذاكرة تخزين مؤقت محلية وتصدير إلى Excel.**

- تجميع تلقائي لبيانات الألعاب والأغلفة ولقطات الشاشة والتقييمات عبر IGDB وMobyGames وRetroAchievements.
- دعم بيانات الإنجازات الكلاسيكية عبر تكامل مباشر مع RetroAchievements API.
- ذاكرة تخزين مؤقت محلية عبر cache_manager.py للوصول السريع دون اتصال بالإنترنت.
- تصدير كتالوج الألعاب والبيانات المجمعة إلى جداول Excel (XLSX) باستخدام openpyxl.
- واجهة سطح مكتب سريعة الاستجابة مبنية بلغة Python وإطار PyQt6 مع طلبات غير متزامنة عبر aiohttp.

ثبت الاعتماديات عبر `pip install -r requirements.txt` وأعد تسمية `settings.example.json` إلى `settings.json` ثم شغل `run.bat` أو `python stormgamesinfo.py` (أو استخدم Setup.exe / Portable.zip من Releases).

</div>

</details>

<details>
<summary><strong>हिन्दी</strong></summary>

<div>

****STORM GAMES INFO** - लोकल कैश और Excel एक्सपोर्ट के साथ IGDB, MobyGames और RetroAchievements गेम मेटाडेटा एग्रीगेटर।**

- IGDB, MobyGames और RetroAchievements से गेम विवरण, कवर, स्क्रीनशॉट और रेटिंग का स्वचालित संग्रह।
- रेट्रो गेम उपलब्धियों और संबंधित मेटाडेटा के लिए RetroAchievements API एकीकरण।
- इंटरनेट के बिना तेज़ ब्राउज़िंग के लिए cache_manager.py द्वारा स्थानीय ऑफ़लाइन कैशिंग।
- openpyxl की मदद से गेम संग्रह को Excel (XLSX) स्प्रेडशीट में एक्सपोर्ट करने की सुविधा।
- aiohttp और requests के साथ तेज़ डेटा लोडिंग तथा Python व PyQt6 पर आधारित डेस्कटॉप इंटरफ़ेस।

`pip install -r requirements.txt` से निर्भरताएं इंस्टॉल करें, `settings.example.json` से `settings.json` बनाएं और `run.bat` या `python stormgamesinfo.py` चलाएं (या Releases से Setup.exe / Portable.zip डाउनलोड करें)।

</div>

</details>

<details>
<summary><strong>বাংলা</strong></summary>

<div>

****STORM GAMES INFO** - লোকাল ক্যাশ ও Excel এক্সপোর্ট সুবিধাযুক্ত IGDB, MobyGames এবং RetroAchievements গেম মেটাডেটা অ্যাগ্রিগেটর।**

- IGDB, MobyGames এবং RetroAchievements থেকে গেমের বিবরণ, কভার, স্ক্রিনশট এবং রেটিং স্বয়ংক্রিয়ভাবে সংগ্রহ করে।
- RetroAchievements API-এর মাধ্যমে রেট্রো গেমের অ্যাচিভমেন্ট সংক্রান্ত তথ্য দেখার সুবিধা।
- অফলাইন ব্যবহারের জন্য cache_manager.py-এর মাধ্যমে দ্রুত লোকাল ক্যাশিং।
- openpyxl ব্যবহার করে সংগ্রহ করা গেমের তালিকা Excel (XLSX) ফাইলে এক্সপোর্ট করার সুবিধা।
- Python, PyQt6 এবং aiohttp-এর মাধ্যমে দ্রুত ও রেসপন্সিভ ডেস্কটপ ইন্টারফেস।

`pip install -r requirements.txt` দিয়ে ডিপেন্ডেন্সি ইনস্টল করুন, `settings.example.json` থেকে `settings.json` তৈরি করে `run.bat` বা `python stormgamesinfo.py` চালান (অথবা Releases থেকে Setup.exe / Portable.zip ব্যবহার করুন)।

</div>

</details>

<details>
<summary><strong>日本語</strong></summary>

<div>

****STORM GAMES INFO** - ローカルキャッシュとExcel出力を備えたIGDB・MobyGames・RetroAchievements対応のゲームメタデータ集約ツール。**

- IGDB、MobyGames、RetroAchievementsからゲーム概要、カバー画像、スクリーンショット、ジャンル、評価を自動取得します。
- RetroAchievements連携によりレトロゲームの実績対応状況や関連メタデータを取得できます。
- cache_manager.pyによるローカルキャッシュでオフライン閲覧や高速な再表示を実現します。
- openpyxlを用いて収集したゲームライブラリをExcel (XLSX) 形式でエクスポートできます。
- PythonとPyQt6によるデスクトップUIとaiohttp / requestsによる非同期通信を組み合わせています。

`pip install -r requirements.txt` で依存関係をインストールし、`settings.example.json` を `settings.json` にコピーして `run.bat` または `python stormgamesinfo.py` を実行してください (Releasesの Setup.exe / Portable.zip も利用可能です)。

</div>

</details>

<details>
<summary><strong>简体中文</strong></summary>

<div>

****STORM GAMES INFO** - 集成本地缓存与 Excel 导出功能的桌面端游戏元数据、封面与成就聚合工具。**

- 通过 IGDB、MobyGames 和 RetroAchievements 自动采集游戏简介、高清封面、截图、类型与评分。
- 集成 RetroAchievements API，用于获取经典复古游戏的成就支持与关联元数据。
- 依托 cache_manager.py 实现本地离线缓存，支持快速浏览并减少重复网络请求。
- 使用 openpyxl 将整理后的游戏库目录导出为 Excel (XLSX) 电子表格。
- 基于 Python 与 PyQt6 构建桌面界面，并结合 aiohttp 和 requests 实现高效异步数据抓取。

使用 `pip install -r requirements.txt` 安装依赖，将 `settings.example.json` 复制为 `settings.json`，然后运行 `run.bat` 或 `python stormgamesinfo.py` (也可从 Releases 下载 Setup.exe / Portable.zip)。

</div>

</details>
