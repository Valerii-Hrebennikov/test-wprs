# Healthy Smile — блокова тема для wprs / WordPress
Zero Rust, zero PHP: `theme.json` + HTML-шаблони. Шрифти Manrope і Inter (кирилиця) лежать у `assets/fonts`.

## Встановлення (wprs)
1. Скопіювати папку в `wp-content/themes/healthy-smile/`.
2. `wprs wp --config=wprs.toml theme activate healthy-smile` або Вигляд → Теми.
3. Створити сторінку «Головна» → у редакторі «Code editor» вставити `content/home.html`; Налаштування → Читання → статична головна.
4. Сторінка послуги: шаблон «Сторінка послуги», вміст `content/service-whitening.html`.
5. Меню: Вигляд → Редактор → Навігація.

## Що треба підтвердити
Усі `[ПІДТВЕРДИТИ]` — лікарі, відгуки, протипоказання, ліцензія, текст згоди. Форма запису — лише розмітка, підключіть Contact Form 7 / вебхук.
