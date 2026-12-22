# Дневник (Nothing OS / Liquid Glass) — сборка IPA через GitHub Actions

## Как получить готовый `.ipa`
1. Создай новый репозиторий на GitHub (например, `dnevnik-ios`).
2. Загрузи все файлы из этого архива в корень репозитория (включая скрытую папку `.github/workflows/build-ipa.yml`).
3. Открой вкладку **Actions** в репозитории → дождись завершения workflow **Build Unsigned IPA** (или запусти его вручную через **Run workflow**).
4. Внизу страницы запуска в блоке **Artifacts** скачай `Dnevnik-unsigned-ipa`.
5. Распакуй и устанавливай `Dnevnik.ipa` через GBox / TrollStore / AltStore.

## Важно
- `project.yml` автоматически генерирует `Dnevnik.xcodeproj` на раннере `macos-15` через `xcodegen`. Открывать Xcode локально не нужно.
- Внутри приложения используются демо-данные: браузерный `WKWebView` не может напрямую обходить CORS и авторизацию ЕСИА на `gosuslugi.ru/school`.
