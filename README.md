# Время: компьютерная версия

Игра на Electron. Сама игра лежит в `www/index.html`.

## Запуск для проверки
    npm install
    npm start

## Сборка через GitHub
1. Создайте репозиторий на GitHub и загрузите туда все файлы из архива.
2. Откройте вкладку Actions и дождитесь окончания сборки (или нажмите Run workflow).
3. Скачайте файлы из раздела Artifacts:
   - vremya-windows: .exe (портативная версия, ставить не нужно)
   - vremya-macos: .dmg
   - vremya-linux: .AppImage

## Локальная сборка
    npm install
    npm run dist
Готовые файлы появятся в папке `dist`.
