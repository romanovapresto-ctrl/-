# Полный расклад: какой файл за что отвечает

Обновлено: 2026-12-05. Всего 114 699 товаров, 4 магазина.

---

## 1. Что грузить в другой чат или ветку GitHub для поиска конкурентов

**Одна ссылка: `matchpack.tar.gz` (2.8 МБ)** — самодостаточный пакет, ничего
больше не нужно. Внутри:

| файл | размер | зачем |
|---|---|---|
| `data/products_slim.csv.gz` | 2.8 МБ | **главный вход**: 114 699 товаров, 12 колонок, без описаний и HTML |
| `data/matched_products.csv` | 796 КБ | уже найденные 2 389 пар одинаковых товаров с разницей цен |
| `data/brands_cross_shop.csv` | 7.9 КБ | бренды в 2+ магазинах с медианами цен |
| `data/categories_cross_shop.csv` | 1.5 КБ | 17 категорий × 4 магазина |
| `data/price_bands_by_category.csv` | 3.8 КБ | распределение цен по полосам |
| `data/brand_price_matrix.csv` | 460 Б | кто в каком бренде дешевле |
| `data/category_summary.csv`, `brands_summary.csv` | 8.8 / 14 КБ | сводки |
| `data/brand_overlap_pairs.csv`, `price_bands.csv` | мелкие | вспомогательные |
| `scripts/*.py` | 5 файлов | скрипты, которыми всё посчитано |
| `README.md` | — | методика поиска совпадений |

Колонки `products_slim.csv`: `domain, url, title, brand, sku, model,
category, subcategory, price, currency, availability, ean`.

**Почему именно слим-версия:** полный `products_all.csv` весит 79 МБ из-за
описаний. Для поиска совпадений описания не нужны — они только мешают
модели и съедают контекст. Слим-версия в 28 раз меньше и содержит всё
необходимое: артикул, бренд, цену, наличие.

---

## 2. Данные (data/)

### 2.1 Главные файлы — нужны

| файл | размер | что внутри |
|---|---|---|
| `data/master/products_all.csv` | 79 МБ | **все товары, 15 колонок**, включая описания. Главный датасет. |
| `data/master/products_all.csv.gz` | 5.6 МБ | то же в архиве — для передачи |
| `data/master/attributes_all.csv` | 227 МБ | все атрибуты товаров (длина/ширина/материал/цоколь…). Нужен, если нужны характеристики, для матчинга — нет |
| `data/matching/matched_products.csv` | 796 КБ | найденные пары товаров с разницей цен |
| `data/master/brands_cross_shop.csv` | 7.8 КБ | 67 брендов в 2+ магазинах |
| `data/master/categories_cross_shop.csv` | 1.4 КБ | 17 категорий по магазинам |
| `data/master/price_bands_by_category.csv` | 3.8 КБ | ценовые полосы |
| `data/master/category_map.csv` | 3.5 КБ | соответствие сырых категорий магазинов общим |
| `data/comparables/brand_price_matrix.csv` | 0.4 КБ | итоговая матрица «бренд × магазин» |

### 2.2 Можно не грузить — производные сводки

| файл | почему не важен |
|---|---|
| `data/comparables/match_brands.csv` | 3 строки, полностью покрывается `brand_price_matrix.csv` |
| `data/comparables/brand_overlap_pairs.csv` | промежуточный расчёт |
| `data/comparables/price_bands.csv` | старая версия, заменена `price_bands_by_category.csv` |
| `data/matching/match_summary.csv` | 5 строк итогов, дублируют выводы |
| `data/master/README.md` | описание схемы, есть в этом отчёте |

### 2.3 Архивы — дубли, не нужны

`analysis_bundle.tar.gz`, `categories_bundle.tar.gz`, `comparables_bundle.tar.gz`,
`master_bundle.tar.gz`, `matching_bundle.tar.gz`, `quality_bundle.tar.gz` —
это упаковки тех же CSV для выгрузки на Drive. Внутри нового ничего нет.

---

## 3. База данных

| файл | размер | что это |
|---|---|---|
| `crawler_master.sqlite3` | 1.0 ГБ | **рабочая база**. Таблицы: `products` (товары), `attributes` (характеристики), `url_frontier` (очередь обхода). Источник истины. |
| `crawler_master.sqlite3.gz` | 123 МБ | сжатый снимок. **Не пролезает в Drive** (лимит 100 МБ на файл) |
| `db_part_00` + `db_part_01` | 90 + 11 МБ | тот же снимок двумя частями. Собрать: `cat db_part_* > crawler_master.sqlite3.gz && gunzip crawler_master.sqlite3.gz` |
| `db_join.sh` | 0.2 КБ | скрипт сборки частей — лежит рядом |
| `crawler_master.sqlite3-wal` / `-shm` | переменный | временные файлы SQLite, **грузятся только вместе с базой и только при остановленных процессах** |

**Что грузить для восстановления:** `db_part_00` + `db_part_01` + `db_join.sh`.
Базу целиком в Drive не положить — она больше лимита.

---

## 4. Код — что за что отвечает

### 4.1 Ядро

| файл | роль |
|---|---|
| `crawler.py` (69 КБ) | **весь сбор**. Команды: `extract` (обход), `discover` (поиск ссылок). Внутри: 4 экстрактора (220svet, svetodom, microdata для fandeco/artlight, JSON-LD), обход очереди `url_frontier`, соблюдение задержек, определение типа страницы |
| `enrich_media.py` | дозагрузка описаний и фото для уже собранных карточек |
| `gen_pagination.py` | генерация страниц пагинации svetodom |
| `enqueue_brandlistings.py` | постановка в очередь страниц по брендам |

### 4.2 Аналитика — нужна для конкуретного сравнения

| файл | что делает |
|---|---|
| `build_master.py` | собирает `products_all.csv` из базы |
| `match_products.py` | **ищет одинаковые товары** между магазинами → `matched_products.csv` |
| `comparables.py` | сводки по брендам/категориям между магазинами |
| `brand_price_matrix.py` | матрица «кто дешевле в бренде» |
| `category_map.py` | сводит сырые категории 4 магазинов к 17 общим |
| `normalize_attrs.py` | приводит атрибуты к единым единицам (см → мм и т.п.) |
| `price_compare.py` | попарное сравнение цен |
| `profile_dataset.py` | профилирование качества данных |
| `verify_pairs.py` | ручная проверка найденных пар |
| `flag_suspect_prices.py` | помечает цены-заглушки (<20 ₽) |
| `build_dashboard.py` | генерирует `dashboard.html` |

### 4.3 Одноразовые починки — можно удалять

| файл | что делал | статус |
|---|---|---|
| `fix_categories_svetodom.py` | дозаполнял категории у 1 144 товаров | сработал, категории в базе |
| `fix_prices.py` | разовая правка цен | отработал |
| `backfill_brand.py` | дозаполнение брендов | отработал |
| `refill_artlight.py` | пересбор artlight | отработал |
| `run_other_pages.py` | обход категорий svetodom | отработал |

---

## 5. Циклы (shell) — что крутится сейчас

| файл | назначение | нужен ли |
|---|---|---|
| `svetodom_slow_loop.sh` | сбор товаров svetodom, 3 запроса/мин | **да**, основной |
| `fandeco_watch.sh` | сторож fandeco + автозапуск сбора | **да** |
| `fandeco_refill_loop.sh` | дозаполняет наличие у 10 тыс. старых карточек fandeco | **да**, временно |
| `stream_guard.sh` | убивает дублирующиеся процессы сбора | **да** |
| `backup_loop.sh` | снимок базы + выгрузка на Drive | **да** |
| `enrich_loop.sh` | обогащение 220svet | да, почти закончил |
| `enrich_svetodom_loop.sh` | обогащение svetodom | **остановлен** — нарушал лимит |
| `svetodom_pages_loop.sh` | обход страниц каталога | **остановлен** — ждёт пустой очереди |
| `svetodom_loop.sh.disabled` | старый цикл | удалять |
| `artlight_loop.sh`, `fandeco_loop.sh`, `svetodom_listing_loop.sh`, `svetodom_other_loop.sh`, `svetodom_watch.sh` | ранние версии | **не важны**, заменены |

---

## 6. Логи (logs/) — диагностика, не данные

`svetodom_slow.log` (50 КБ) — основной поток svetodom.
`svetodom_stdout.log`, `svetodom_pages.log` — вторичные.
`fandeco_stdout.log`, `fandeco_refill.log` (20 КБ) — fandeco.
`enrich_220svet.log` (26 КБ), `enrich_svetodom.log`, `enrich.log` — обогащение.
`stream_guard.log` — кто кого убил.
`backup.log` — снимки.
`artlight_*`, `other_*`, `listing_*`, `svetodom_loop.log`, `svetodom_watch.log`,
`fandeco_loop.log`, `fix_prices.log` — **мёртвые**, от прошлых циклов.

Логи никуда не грузятся. Нужны только мне для замера скорости.

---

## 7. Диагностика источников (probe/) — 48 файлов, 4.5 МБ

Это пробы: robots.txt, sitemap, HTML-образцы карточек, ответы заблокированных
сайтов. Нужны, чтобы понять структуру нового магазина перед добавлением.

| файл | что даёт |
|---|---|
| `*__robots.txt` | правила обхода, задержки |
| `*__sitemap*.xml` | карта сайта, оценка объёма |
| `sample_220svet.html`, `sample_svetodom.html` | образцы карточек для написания парсера |
| `px_*_climate-group.ru.*`, `px_*_tochka-sveta.ru.*`, `px_*_etm.ru.*` | **доказательства блокировки** трёх сайтов |
| `fn.js`, `p1.html`, `sm1.xml`, `menu_*.html` | обрывки разведки, **мусор**, можно удалять |

Для конкурентного анализа не нужен ни один файл из `probe/`.
Но `px_*` стоит сохранить как документальное подтверждение блокировок.

---

## 8. Отчёты

| файл | что это |
|---|---|
| **`NIGHT_STATUS.md`** | последний отчёт цикла |
| `FILE_INVENTORY.md` | этот файл |
| `dashboard.html` | наглядная сводка, открывается в браузере |
| `STATUS.md` | устаревший, заменён `NIGHT_STATUS.md` |

---

## 9. Итого: что нести в другой чат

**Минимум — один файл:** `matchpack.tar.gz`.

**Если нужны полные описания и характеристики:** добавить
`data/master/products_all.csv.gz` (5.6 МБ) и, при необходимости,
`data/master/attributes_all.csv` (227 МБ, лучше не грузить — режется по
брендам).

**Чего точно не грузить:** базу (1 ГБ), `db_part_*`, `probe/`, `logs/`,
любые `*_bundle.tar.gz`, `__pycache__`, `menu_*.html`.

---

## 10. Про GitHub

Токен, который у меня есть, — **только на чтение**. Пушить в репозиторий я им
не могу. Если нужна ветка с этим пакетом — нужен токен с правом `contents:
write`. Пока пакет лежит на Drive одним архивом, и его достаточно.
