# Кроссплатформенная упаковка Butterfly Studio

Проект полностью готов для запуска и сборки под **Windows**, **Android** и **iOS / iPadOS** из единой кодовой базы (`index.html` + `assets/`).

---

## 1. Windows (2 способа)
### Способ A: PWA через Edge / Chrome (самый быстрый)
1. Откройте опубликованный HTTPS-адрес сайта (например, GitHub Pages) в **Microsoft Edge** или **Google Chrome**.
2. Нажмите на иконку **«Установить приложение»** в правой части адресной строки — Butterfly Studio появится в меню «Пуск» и будет открываться как отдельное окно.

### Способ B: Нативный `.exe` / `.msi` установщик (Tauri / WebView2)
В проекте уже подготовлен `tauri.conf.json` и скрипт `win:tauri:build` в `package.json`:
```bash
npm install
npm run build:www
npm install -D @tauri-apps/cli
npx tauri init --ci
npm run win:tauri:build
```
*(На Windows 10/11 системный WebView2 уже встроен, поэтому готовый `.exe` получается компактным).*

---

## 2. Android (APK / AAB через Capacitor)
1. Установите **Node.js** и **Android Studio**.
2. Выполните:
```bash
npm install
npm run android:init
npm run android:open
```
3. В Android Studio нажмите **Build → Generate Signed Bundle / APK** для `.apk` или публикации в Google Play.
*(Также работает как PWA: Chrome → меню `⋮` → «Добавить на главный экран»).*

---

## 3. iOS / iPadOS (Xcode / App Store через Capacitor)
1. На Mac с установленным **Xcode** выполните:
```bash
npm install
npm run ios:init
npm run ios:open
```
2. В Xcode выберите Team, Bundle ID (`com.butterflystudio.app`), добавьте `NSPhotoLibraryAddUsageDescription` в `Info.plist` и соберите через **Product → Archive**.
*(Также работает мгновенно как PWA: Safari → «Поделиться» → «На экран “Домой”»).*
