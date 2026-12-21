# Үч айлар — трекер с синхронизацией

Файлы для GitHub Pages: `index.html`, `firebase-config.js`, `manifest.json`, `icon-192.png`, `icon-512.png`.
`firestore.rules` — правила базы, их вставляют в Firebase (в репозиторий можно тоже положить).

## 1. Firebase (≈10 минут)
1. https://console.firebase.google.com → **Add project** (например, `uch-ai`). Google Analytics можно выключить.
2. **Build → Authentication → Get started → Sign-in method**: включите **Email/Password** и **Google**.
3. **Build → Firestore Database → Create database** → регион любой (например `eur3`) → *Start in production mode*.
   Вкладка **Rules** → вставьте содержимое `firestore.rules` → **Publish**.
4. ⚙ **Project settings → Your apps → </> (Web)** → зарегистрируйте приложение → скопируйте значения из `firebaseConfig`
   в файл `firebase-config.js` (вместо `PASTE_...`).

## 2. GitHub Pages
1. Новый репозиторий (например, `uch-ai` в вашей организации) → загрузите 5 файлов.
2. **Settings → Pages → Deploy from a branch → main / (root)** → Save. Через минуту появится ссылка
   `https://<имя>.github.io/uch-ai/`.

## 3. Разрешить домен
Firebase → **Authentication → Settings → Authorized domains → Add domain** → `<имя>.github.io`.
Без этого вход через Google не заработает.

## Как это работает
- Без входа всё работает как раньше — отметки хранятся только на этом устройстве.
- После входа (Google или email + пароль) отметки сохраняются в облаке и появляются на телефоне, планшете и ноутбуке.
  Отметки, сделанные до входа, не теряются — они объединяются с облачными.
- Каждый видит только свои данные (так настроены правила Firestore).
- Если ссылку открыли внутри Instagram, вход через Google может не сработать — в окне входа есть подсказка:
  войти по email или открыть ссылку в Safari/Chrome.
- На телефоне: «Поделиться → На экран "Домой"» — приложение появится с названием «Үч айлар».
- Через 2–3 секунды после открытия на телефоне появляется окно «Добавить на экран?» с инструкцией под устройство:
  iPhone (кнопка «Поделиться» → «На экран „Домой“»), Android (кнопка «Добавить на экран» или меню ⋮),
  внутри Instagram — сначала «Открыть в браузере». «Позже» — снова через 3 дня; «Больше не показывать» — навсегда.
  Если приложение уже открыто с экрана «Домой», окно не появляется.
