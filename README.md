# Сайт фанатской озвучки — как выложить на Vercel

## Что в папке
- `index.html` — весь сайт. Настройки (название студии, ссылки на донаты и моды, отзывы, поддержавшие, счётчик) — в начале файла, в блоке «НАСТРОЙКИ САЙТА».
- `covers/` — обложки игр (WebP).
- `voice/` — сюда кладите mp3-отрывки озвучки (имена файлов — в `voice/README.txt`).
- `vendor/` — своя копия 3D-библиотеки Three.js (сайт не зависит от внешнего CDN).
- `preview.jpg` — картинка для превью ссылки в соцсетях.
- `vercel.json` — настройки кэша для Vercel.

## Выложить через GitHub
1. Создайте репозиторий на github.com и загрузите в него **содержимое** этой папки (Add file → Upload files).
2. На vercel.com: Add New → Project → выберите репозиторий.
3. Framework Preset: **Other**. Build Command и Output Directory — оставить пустыми.
4. Deploy.

## Выложить из командной строки
```
cd путь\к\ozvuchka-vercel
npx vercel          # пробная версия
npx vercel --prod   # основная версия
```

## После первой публикации
1. В `index.html` замените `content="preview.jpg"` на полный адрес, например
   `content="https://ваш-сайт.vercel.app/preview.jpg"` — иначе в Telegram/VK не будет картинки.
2. Проверьте сайт с телефона без VPN.
3. Свой домен: Project → Settings → Domains.

Ссылка на конкретную игру: `https://ваш-сайт.vercel.app/#skyrim`.
