# STATUS — apkstart (форк) — памятка для агентов и разработчиков

_Обновлено: 2026-12-30. Проверено через GitHub API и код ветки `main`._

## Что это за репозиторий
**Форк** [RoutineMiku/apkstart](https://github.com/RoutineMiku/apkstart) (MIT, ~14k звёзд) — «ApkStart»:
запуск Android-приложений на Windows 10/11 x64 как обычных программ. Двойной клик по `.apk` → разбор →
установка → ярлык на рабочем столе и в «Пуске»; приложение открывается отдельным окном.
Под капотом — Android Emulator (QEMU) с образом x86_64 API 34, которым управляет Electron-оболочка.

## Отношение к апстриму (важно)
- Форк создан 2026-11-16, ветка `main` стоит на коммите апстрима `ecc67e7` (версия **0.4.4**, `package.json:4`).
- Сравнение `RoutineMiku/apkstart:main...Finn013/apkstart:main` (на 2026-12-30): **ahead 0, behind 104**.
  То есть **у Finn013 нет собственных изменений** (до этого STATUS.md); апстрим ушёл вперёд до **0.6.7** (2026-12-15).
- Рекомендация: перед любой работой синхронизировать форк с апстримом (кнопка «Sync fork» / `git pull upstream main`),
  иначе правки будут против кода двухмесячной давности.

## Стек
- Electron 33 + electron-builder 26 (NSIS), Node ≥ 20, только Windows (`"os": ["win32"]`).
- Оболочка без сторонних зависимостей: ZIP/PNG/ICO/AXML/ARSC парсеры написаны вручную (`src/core/`).
- PowerShell-скрипты для управления окнами Windows (`src/core/win/*.ps1`), встроенный C# хук мыши.
- Документация и интерфейс — на китайском.

## Карта файлов
- `src/main.js` (~2000 стр.) — главный процесс: окна, трей, single-instance, CLI, IPC.
- `src/core/` — `apk.js`/`axml.js`/`arsc.js`/`zip.js` (разбор APK), `adb.js` (клиент adb), `engine.js`/`emulator.js`/`provision.js` (запуск/развёртывание рантайма, образы API 34), `installer.js` (конвейер установки), `shortcut.js`/`png.js` (ICO и .lnk), `assoc.js` (ассоциация .apk в HKCU), `sharer.js` (синхронизация `%USERPROFILE%\ApkStartShared` ↔ `/sdcard/ApkStartShared`), `appwin.js`/`windowctl.js`/`display.js`/`pointer.js` (окна, поворот, мышь), `updater.js`/`download.js`/`sources.js` (обновления GitHub/Gitee с замером скорости), `store.js` (настройки).
- `src/ui/` — интерфейс (чистые HTML/CSS/JS).
- `build/` — `pack.js` (portable), `prepare-runtime.js`/`slim-runtime.js`/`fetch-runtime.js` (подготовка рантайма), `zip.js`, `installer.nsh`, `seed/userdata.img.gz`.
- `test/` — юнит-тесты (`run-tests.js`, `engine-test.js`, `auto-test.js`) + ручные PowerShell-пробы.
- `docs/ARCHITECTURE.md`, `docs/CODE-WALKTHROUGH*.md`, `docs/DEV-ENV.md` — подробная документация апстрима.
- `.github/workflows/ci.yml` (тесты на Windows, Node 20/22), `release.yml`.

## Сборка и запуск (из README апстрима)
```
npm install
npm start                 # первый запуск скачивает adb / Emulator / системный образ (~ГБ)
npm run assoc:on          # двойной клик по .apk
npm run pack              # portable → dist/ApkStart-win64-portable/
npm test                  # юнит-тесты (без сети)
npm run runtime && npm run build:exe   # установщик со встроенным рантаймом (~1.3 ГБ)
```
Нужна Windows с аппаратной виртуализацией. Репозиторий большой (~14 МБ) — клонировать с `--depth 1 --filter=blob:limit=1m`.

## Что сделано
Всё — работа апстрима (до 0.4.4 в этом форке). Собственных доработок Finn013 нет.

## Незавершённое / известные проблемы
- Форк отстаёт на 104 коммита / 3 минорные версии (0.4.4 → 0.6.7); в апстриме после форка исправлены ландшафт, встраивание окна, понижение версии при установке и др. (по сообщениям коммитов апстрима).
- TODO/FIXME в `src/`, `build/`, `scripts/` нет.
- Не ясна цель форка (вероятно — эксперименты с запуском своих APK, например Persona/WVC Phone, на ПК) — уточнить у владельца.

## Связанные репозитории
- Апстрим: RoutineMiku/apkstart (GitHub) и зеркало gitee.com/daily-miku/apkstart.
- Кодовой связи с другими репозиториями Finn013 нет.

## Соглашения / подводные камни
- Не менять `package.json` (`author`, `repository`, ссылки на релизы) без нужды — от них зависит апдейтер (обновления тянутся с релизов RoutineMiku).
- Для zip-релиза использовать `node build/zip.js`, а не `Compress-Archive` (README: иначе архив больше и не влезает в лимит Gitee).
- Свои изменения лучше держать в отдельной ветке, чтобы `main` синхронизировалась с апстримом без конфликтов.
