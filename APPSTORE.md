# Публикация Butterfly Studio в App Store и установка на iPhone

## Вариант 1: Мгновенно и бесплатно на iPhone (PWA)
1. Залейте все файлы из `Butterfly-Studio-PWA.zip` на любой бесплатный HTTPS-хостинг (GitHub Pages, Netlify или Vercel).
2. Откройте ссылку на iPhone в **Safari**.
3. Нажмите **«Поделиться»** → **«На экран “Домой”»** — приложение установится с розовой иконкой бабочки и будет открываться на весь экран без рамок браузера.

## Вариант 2: Официальная публикация в Apple App Store (через Capacitor)
В проекте уже подготовлены `package.json` и `capacitor.config.json`.

### Что понадобится
- Компьютер Mac с установленным **Xcode** (или облачная сборка Mac в Codemagic / GitHub Actions).
- Аккаунт **Apple Developer Program** ($99/год).

### Шаги сборки
```bash
npm install
npm run ios:init
npm run ios:open
```
После этого откроется Xcode:
1. В разделе **Signing & Capabilities** выберите свою команду (Team) и уникальный Bundle Identifier (например, `com.yourname.butterflystudio`).
2. Добавьте иконку `icon-512.png` (и при необходимости 1024×1024 для App Store) в `App/Assets.xcassets/AppIcon.appiconset`.
3. В `Info.plist` проверьте разрешения (для сохранения фото в галерею добавьте `NSPhotoLibraryAddUsageDescription` с текстом: *«Чтобы сохранять готовые коллажи в Фото»*).
4. Выберите **Product → Archive** → **Distribute App → App Store Connect**.

### Чек-лист перед отправкой на модерацию Apple
- Все фотографии обрабатываются локально на устройстве (текст о приватности уже встроен в окно `?` внутри приложения).
- Подготовьте 3–5 скриншотов коллажей и красивую карточку в App Store Connect.
