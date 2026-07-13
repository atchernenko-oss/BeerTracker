# Пенометр — журнал пива

Готовый статический сайт. Сборка не нужна — это обычные `index.html` + `app.js`.
Данные хранятся в `localStorage` браузера (на каждом устройстве свои, ничего не уходит на сервер).

## Публикация на GitHub Pages

### Способ 1 — через сайт GitHub (без командной строки)

1. Создай новый репозиторий на https://github.com/new (например `penometr`), Public.
2. На странице репозитория нажми **Add file → Upload files** и перетащи файлы из этой папки:
   `index.html`, `app.js`, `.nojekyll` (README по желанию). Нажми **Commit changes**.
3. Открой **Settings → Pages**.
4. В **Build and deployment → Source** выбери **Deploy from a branch**,
   ветку **main** и папку **/(root)**. Нажми **Save**.
5. Через 1–2 минуты сайт будет доступен по адресу
   `https://<твой-логин>.github.io/penometr/`.

Файл `.nojekyll` пустой — он нужен, чтобы GitHub не обрабатывал сайт через Jekyll.
Если файлов `.nojekyll` не видно при загрузке — включи показ скрытых файлов или создай его
кнопкой **Add file → Create new file** с именем `.nojekyll`.

### Способ 2 — через git (командная строка)

```bash
cd путь/к/этой/папке
git init
git add .
git commit -m "Пенометр"
git branch -M main
git remote add origin https://github.com/<твой-логин>/penometr.git
git push -u origin main
```

Затем выполни шаги 3–5 из Способа 1 (Settings → Pages).

## Локальный запуск

Просто открой `index.html` в браузере, либо подними локальный сервер:

```bash
python3 -m http.server 8000
# затем открой http://localhost:8000
```
