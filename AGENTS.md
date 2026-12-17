# AGENTS.md

Инструкции для coding-агентов, работающих с этим репозиторием. Обычные пользователи должны читать `README.md`; здесь собрано то, что нужно агенту для сборки, тестов и безопасных изменений.

## Обзор проекта

- **TG WS Proxy для Android** — локальный MTProto-прокси Telegram (`127.0.0.1:1443`) на чистом Kotlin + OkHttp HTTP/2, без нативных `.so`-библиотек и сторонних рантаймов.
- Это **форк** `https://github.com/requiemxdxd/android-tg-ws-proxy`; исходное протокольное ядро — `https://github.com/Flowseal/tg-ws-proxy` (`v1.12.0`).
- Актуальный репозиторий и релизы: `https://github.com/EfoneMax/android-tg-ws-proxy`.
- UI: Jetpack Compose + Material 3, включая Material You и 8 палитр.

## Структура

```text
app/src/main/java/com/requiemsystems/tgwsproxy/
├── core/                  # Сетевое ядро: MTProto, Fake TLS, WS/H2/TCP-пулы, DNS, RouteAutoTuner, AppUpdater
├── ui/
│   ├── components/        # Карточки, диалоги обновлений, Markdown-рендерер
│   ├── screens/           # Прокси, Настройки, Логи, Инфо
│   └── theme/             # Compose-тема, типографика, палитры
├── MainActivity.kt        # Корневой экран и навигация
├── ProxyService.kt        # Foreground-сервис, телеметрия, жизненный цикл
├── ProxyController.kt     # Конфигурация и запуск/остановка туннеля
├── SettingsStore.kt       # DataStore-настройки (@Immutable-снимки)
├── NetworkMonitor.kt      # Переключение Wi-Fi / мобильной сети
├── ProxyTileService.kt    # Плитка Quick Settings
├── BootReceiver.kt        # Автозапуск после перезагрузки
├── BatteryOptimizationHelper.kt
└── LogEntry.kt            # Модель живого лога
scripts/sign-release-checksums.sh   # Генерация SHA256SUMS + RSA-подписи
security/                            # Публичный сертификат и ключ подписи релизов
.github/workflows/                   # android-ci.yml и release.yml
docs/screenshots/                    # Скриншоты для README
```

## Окружение и сборка

- JDK **21** (проект собирался и на 17), Gradle wrapper **9.6.0**, Android SDK: `compileSdk 35`, `minSdk 24`, `targetSdk 35`.
- SDK задаётся либо через `sdk.dir` в `local.properties`, либо через переменную окружения `ANDROID_HOME`.
- `local.properties` и `keystore/` **не коммитятся** (уже в `.gitignore`). Если нужно подписать релиз локально, пользователь заполняет `local.properties` сам; агенту не следует просить пароли в чат.

В этой среде SDK находится по пути `/home/user/Android/Sdk`; рабочие команды:

```bash
ANDROID_HOME=/home/user/Android/Sdk ./gradlew testDebugUnitTest --no-daemon
ANDROID_HOME=/home/user/Android/Sdk ./gradlew assembleDebug --no-daemon
ANDROID_HOME=/home/user/Android/Sdk ./gradlew assembleRelease --no-daemon   # нужны ключи в local.properties
```

## Тесты

- Юнит-тесты: `app/src/test/java/com/requiemsystems/tgwsproxy/ProxyCoreTest.kt`.
- Гонка тестов перед коммитом: `./gradlew testDebugUnitTest --no-daemon`.
- CI: `.github/workflows/android-ci.yml` (тесты + debug APK) и `.github/workflows/release.yml` (подписанный релиз по тегу `v*`).
- При изменении сетевого ядра добавляйте/обновляйте тест в `ProxyCoreTest.kt`, а не только «проверяю, что компилируется».

## Конфигурация обновлений и релиз

- Источник обновлений задаётся в `gradle.properties`: `githubOwner` и `githubRepo`. Они попадают в `BuildConfig.GITHUB_OWNER` / `GITHUB_REPO`, и `AppUpdater` строит оттуда API-запрос, ссылки на релизы, Issues, Discussions и блок «О приложении».
- **Не хардкодьте `requiemxdxd`** в коде приложения — это приведёт к проверке обновлений не этого форка.
- Приложение только показывает диалог с changelog и открывает страницу релиза; оно **не скачивает и не устанавливает APK автоматически**.
- Релиз public'уется по тегу `v*`. `versionName` в `app/build.gradle.kts` обязан совпадать с тегом (без `v`), иначе workflow упадёт на проверке.
- Для GitHub Actions нужны 4 repository secrets: `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`. Не сохраняйте их в репозитории и не выводите в логи.
- `scripts/sign-release-checksums.sh` создаёт `SHA256SUMS`, `SHA256SUMS.sig` и копирует публичные сертификат/ключ в каталог релиза. Проверка:

```bash
sha256sum -c SHA256SUMS
openssl dgst -sha256 -verify release-signing-pubkey.pem -signature SHA256SUMS.sig SHA256SUMS
apksigner verify --verbose --print-certs TG-WS-Proxy-v*-release.apk
```

## Стиль и соглашения

- Kotlin, 4 пробела, без wildcard-импортов, имена файлов/классов соответствуют существующим (`core/`, `ui/`, `Proxy*`).
- Compose: Material 3, `stringResource` для всех пользовательских строк (английские и русские ресурсы обновлять вместе).
- Апострофы в Android string resources экранируются как `\'`; не заменяйте их на голый `'` — `aapt` упадёт с `Invalid unicode escape sequence`.
- Логирование — через `ProxyLogger` с понятным `routeBadge`. **Никогда не логируйте MTProto-секрет, ключи и пароли.**
- Сетевые константы (Domains, DC IPs, URL) держите в `ProxyConstants`, а не разбрасывайте по файлам.

## Безопасность

- Никогда не коммитьте `keystore/`, `local.properties`, `*.jks`, секреты и приватные ключи.
- Если меняется ключ подписи, одновременно обновите `security/release-signing-cert.pem`, `security/release-signing-pubkey.pem` и отпечатки в README — иначе скрипт подписи упадёт на верификации.
- Список Cloudflare-доменов подтягивается с `raw.githubusercontent.com/Flowseal/tg-ws-proxy`; это доверенный апстрим, но при компрометации источника меняются маршруты.
- Не добавляйте в репозиторий скрытые инструкции для ИИ, base64-пайлоады, `curl | sh`, `eval`, обращения к `~/.ssh`, env-секретам или сетевую отправку данных без явной цели и одобрения.
- Перед применением изменений из апстрима/внешних PR просматривайте diff по файлам, скриптам и бинарникам (PNG-метаданные тоже).

## Git и апстрим

- `origin` — форк `EfoneMax`; `upstream` — `requiemxdxd`. Истории переписаны, поэтому хеши совпадающих коммитов различаются: для переноса одного изменения используйте `git cherry-pick <sha>` и сверяйте дерево, а не слепой merge.
- Локальный автор в этом репозитории: `EfoneMax <efonemax@gmail.com>`. Глобальный git author трогать не нужно.
- Не делайте `push --force` и не пересоздавайте теги/релизы без явного подтверждения пользователя.
- Коммиты на русском или английском — короткая строка вида `v1.2.2: ...` / `fix(...): ...`; перед коммитом чтобы дерево было зелёным по тестам.
