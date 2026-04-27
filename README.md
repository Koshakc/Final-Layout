# CPS — Сервисный центр

Вёрстка страницы «Услуги и сервисы» для CPS.

## 🔗 GitHub Pages

**[https://Koshakc.github.io/Final-Layout/](https://github.com/Koshakc/Final-Layout.git)**


---

## Стек

| Технология | Использование |
|---|---|
| HTML5 | Семантическая разметка |
| SCSS + BEM | Стилизация, блочная архитектура |
| Vanilla JS ES6+ | Интерактив без зависимостей |
| GitHub Actions | Автодеплой на GitHub Pages |

## Структура

```
cps-landing/
├── src/
│   ├── fonts/           # TT Lakes Regular / Medium / Bold
│   ├── js/main.js
│   ├── scss/
│   │   ├── _variables.scss
│   │   ├── _mixins.scss
│   │   ├── _fonts.scss
│   │   ├── _base.scss
│   │   ├── _index.scss
│   │   ├── main.scss
│   │   └── blocks/      # БЭМ-блоки (1 файл = 1 блок)
│   └── index.html
├── dist/                # Собирается автоматически
├── .github/workflows/deploy.yml
├── package.json
└── README.md
```

## Локальный запуск

```bash
npm install
npm run dev
```

Откройте `dist/index.html` в браузере.

## Деплой

```bash
git init
git add .
git commit -m "init: CPS landing"
git remote add origin https://github.com/YOUR-USERNAME/cps-landing.git
git push -u origin main
```

Затем: **Settings → Pages → Source → GitHub Actions**

## Чеклист
