# Комплект QR-меню для Тильды

Страница: `dubrest.ru/menu`. Вставка через блок T123 / HTML. Тильду не публиковать из этого комплекта.

## Что вставить в T123

Скопировать целиком `/cursor/stores/self/docs/tilda-menu-kit/index.html`.

После загрузки файлов в Тильду заменить в этом HTML адреса `css/tilda-menu.css`, `js/config.js`, `js/gsap.min.js`, `js/CustomEase.min.js`, `js/menu.js` на URL файлов Тильды. В `js/config.js` при необходимости указать `window.DUB_MENU_BASE` или карту `window.DUB_TILDA_FILES`.

На странице должны остаться `#app` и `#fade`. Скрипты: GSAP, CustomEase, `menu.js`. Данные: `menu-data.json`, `menu-i18n.json`.

Внутри одной страницы `/menu` экраны открываются якорем: `#/`, `#/kitchen`, `#/bar`, `#/wine`, `#/search`, `#/meals/…`, `#/drinks/…`, `#/wines/…`. Поиск и заказ — панели поверх каталога и слайда. Языки RU / EN / CH, корзина, анимации GSAP сохранены.

## Файлы комплекта

Корень `/cursor/stores/self/docs/tilda-menu-kit/`:

- `README.md` — эта записка
- `index.html` — разметка для T123
- `css/tilda-menu.css` — стили меню, десктоп, планшет, телефон
- `js/config.js` — база путей после загрузки в Тильду
- `js/menu.js` — поведение меню
- `js/gsap.min.js` — анимации
- `js/CustomEase.min.js` — кривые анимаций
- `data/menu-data.json` — блюда, цены, фото, сочетания
- `data/menu-i18n.json` — переводы
- `fonts/munterra-400.woff`
- `fonts/munterra-400.ttf`
- `fonts/CSTM_Xprmntl_02_Ital.woff`
- `fonts/PTF55F.woff`
- `fonts/PT_Serif-Web-Italic.woff`
- `brand/logo-full-black.png` — логотип главной меню
- `assets/logo-head-white.png`
- `assets/sig_dark.png`
- `assets/sig_white.png`
- `assets/c_brus.jpg`
- `assets/c_paltus.jpg`
- `assets/c_tuna.jpg`
- `assets/home/snacks.webp`
- `assets/home/hot.webp`
- `assets/home/drinks.webp`
- `assets/home/desserts.webp`
- `assets/home/wine.webp`
- `assets/kitchen/cards/` — 65 фото карточек кухни
- `assets/kitchen/details/` — 65 фото слайдов кухни
- `assets/bar/cards/` — 112 фото карточек бара
- `assets/bar/arches/` — 112 фото слайдов бара
- `assets/wines/cards/` — 94 фото карточек вина
- `assets/wines/arches/` — 94 фото слайдов вина

## Что загрузить в Тильду

Загрузить все файлы комплекта, кроме `README.md`:

1. CSS: `css/tilda-menu.css`
2. Скрипты: `js/config.js`, `js/gsap.min.js`, `js/CustomEase.min.js`, `js/menu.js`
3. Данные: `data/menu-data.json`, `data/menu-i18n.json`
4. Шрифты из `fonts/`
5. Логотип `brand/logo-full-black.png`
6. Все файлы из `assets/`, включая кухню, бар, вино и главную меню

Тильда выдаёт каждому файлу свой URL и не сохраняет папки. После загрузки либо задать общий `DUB_MENU_BASE`, если файлы лежат вместе, либо прописать адреса в `DUB_TILDA_FILES`. В CSS заменить `../fonts/` и `../assets/` на URL Тильды, если стили открываются с CDN Тильды.

## Что в комплект не вошло

- Публикация Тильды и вход в редактор: по заданию не делались.
- Живой личный хост `dubrovsky.apps.grok.bot`: закрыт входом, его адреса нельзя дать гостям Тильды. Фото кухни взяты из архива тех же файлов меню и лежат в комплекте.
- Арки главной сайта Тильды: это другая страница, не QR-меню.
- Страницы сайта вне `/menu`.
- 25 блюд кухни и 59 позиций бара без фото: так в текущем `menu-data.json`, отдельных файлов для них нет.
