# Salvajes Kosturas — концепт сайта

Статический одностраничный сайт для бренда одежды **Salvajes Kosturas**.
Стиль: панк / альтернативный streetwear, смелая типографика, «зиновый» лукбук.

- Живой сайт: https://egorbasist-hub.github.io/salvajes-kosturas/
- Репозиторий: https://github.com/egorbasist-hub/salvajes-kosturas

## Файлы

- `index.html` — весь сайт: HTML + CSS + JS, без сборки и зависимостей.
- `assets/images/favicon.png` — фавикон: череп из эмблемы.
- `assets/images/logo-skull.png` — череп для шапки и мобильного меню.
- `assets/images/logo-emblem.png` — прозрачная эмблема для футера.

Открыть локально: просто открой `index.html` в браузере.

## Что уже есть

- Три языка: испанский (по умолчанию), каталанский, английский.
- Адаптивная вёрстка: десктоп, планшет, телефон.
- Мобильное меню и переключатель языков.
- Секции: hero, манифест, Drop 01 (5 вещей), Lookbook 01, процесс, заказ «a medida», контакты.
- В Lookbook 01 — 6 реальных студийных фото: вещи в движении и вторая подача уже готовых моделей.
- Все пять вещей Drop 01 с реальными фото; постеров-плейсхолдеров нет.
- Кнопки заказа ведут в Instagram / WhatsApp; пока контакты не заполнены — показывают тост «Contacto pendiente de configurar».
- Эмблема: череп в шапке, полная эмблема в футере, череп в favicon.

## Перед публикацией заполнить

### 1. Контакты

В `index.html` найди:

```js
const CONTACT = {
  instagram: "",
  whatsapp: ""
};
```

- `instagram` — ник без `@`, например `salvajeskosturas`.
- `whatsapp` — цифры с кодом страны, без `+`, пробелов и скобок.

После заполнения кнопки начнут открывать Instagram/WhatsApp. Пока пусто — будет тост.

### 2. Фото

Все пять слотов с реальными фото:

- `assets/images/vestido-pistolera.jpg` — hero и карточка Vestido Pistolera;
- `assets/images/corset-guerra.jpg` — карточка Corsé de Guerra;
- `assets/images/vestido-hebillas.jpg` — карточка Vestido de Hebillas;
- `assets/images/arnes-rosas.jpg` — карточка Arnés de Rosas;
- `assets/images/arnes-engranaje.jpg` — отдельная карточка Arnés de Engranaje (широкий блок).
- `assets/images/lookbook-01-pistolera-back.jpg` … `lookbook-06-charol-animal.jpg` — шесть фото для Lookbook 01.

Нужны дополнительные фото:

- 1–2 фото мастерской/процесса;
- фото деталей: застёжки, швы, посадка;
- логотип, если есть (сейчас только текстовая марка).

Пришли фото — я вставлю их в нужные слоты и проверю кадрирование. Не ставь стоковые фото как работы бренда.

### 3. Продукты

Названия и описания в Drop 01 — драфт:

- Vestido Pistolera
- Corsé de Guerra
- Vestido de Hebillas
- Arnés de Rosas
- Arnés de Engranaje

В Lookbook 01 также есть прототип **Vestido de Barrio** — пока вне Drop 01; если его нужно продавать, добавлю шестым слотом.

Нужно подтвердить: названия, ткани, цены/«цена по запросу», размеры, сроки пошива, доставка/самовывоз.

### 4. Юридическое

Для коммерческого сайта в Испании перед запуском обычно нужны:

- aviso legal;
- política de privacidad;
- política de cookies (если появится аналитика).

Это отдельные страницы; сейчас их нет.

## Публикация

Сайт пока **не опубликован**. Когда будут контакты и фото, можно:

1. Сделать отдельный GitHub-репозиторий и GitHub Pages (как у Laser Craft BCN);
2. Или Netlify/Cloudflare Pages.

Не смешивать с сайтом Laser Craft BCN: это отдельный бренд и отдельный репозиторий.

## Заметки

- Цены, размерная сетка, корзина и оплата не добавлены — по запросу.
- Instagram/WhatsApp выбраны как основной канал заказа; формы и корзины нет.
- Локация бренда на сайте явно не указана; «Barcelona» нигде не утверждается, пока не подтверждено.
