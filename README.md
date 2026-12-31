<div align="center">

# DnsSwitcher

Быстрое переключение DNS-профилей в Windows через приложение, системный трей или CLI.

**Русский** · [English](README_EN.md)

[![Version](https://img.shields.io/badge/version-v1.6.0-247E78?style=for-the-badge)](https://github.com/Regstar2/dns-switcher/releases/tag/v1.6.0)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D4?style=for-the-badge&logo=windows&logoColor=white)](#требования)
[![CI](https://github.com/Regstar2/dns-switcher/actions/workflows/ci.yml/badge.svg)](https://github.com/Regstar2/dns-switcher/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-MIT-2EA44F?style=for-the-badge)](LICENSE.md)

[🌐 Страница проекта](https://regstar2.github.io/projects/dns-switcher/ru/) · [English website](https://regstar2.github.io/projects/dns-switcher/)

[Скачать](https://github.com/Regstar2/dns-switcher/releases/tag/v1.6.0) · [Скриншоты](#скриншоты) · [Быстрый старт](#быстрый-старт) · [Документация](#документация) · [История изменений](CHANGELOG.md)

</div>

![Главное окно в тёмной теме. Текущий DNS и выбранный профиль Cloudflare](docs/assets/screenshots/v1.6.0/main-dark.png)

В левой части окна выберите профиль, а справа сравните его с текущими DNS-серверами адаптера. Выбор профиля не меняет настройки сети. Для переключения нажмите **Применить профиль**, для возврата к DHCP — **Вернуть авто DNS**.

## Возможности

- Создавайте профили IPv4 и IPv6, импортируйте и экспортируйте их.
- Переключайте DNS в главном окне, из системного трея или через CLI.
- Проверяйте доступность сайтов и сравнивайте время ответа DNS-серверов.
- В **DNS Health Failover** задайте тестовые домены, порог ошибок и порядок резервных профилей.
- В **Split DNS** укажите, какие домены нужно разрешать через отдельные серверы. Правила применяются через Windows NRPT.

## Скриншоты

В версии **1.6.0** обе темы используют шрифт Inter и палитру Regstar. В настройках можно выбрать светлую или тёмную тему либо использовать тему Windows.

![Главное окно в светлой теме](docs/assets/screenshots/v1.6.0/main-light.png)

| Редактор профиля | Настройки приложения |
|---|---|
| ![Адреса IPv4 и IPv6 профиля Cloudflare](docs/assets/screenshots/v1.6.0/editor-light.png) | ![Язык, тема и поведение приложения](docs/assets/screenshots/v1.6.0/settings-dark.png) |

| DNS Health Failover | Split DNS |
|---|---|
| ![Проверки DNS и резервные профили](docs/assets/screenshots/v1.6.0/health-dark.png) | ![Редактор правил для доменов](docs/assets/screenshots/v1.6.0/split-dark.png) |


## Быстрый старт

1. Скачайте `DnsSwitcher-1.6.0-win-x64-setup.exe` из [GitHub Release v1.6.0](https://github.com/Regstar2/dns-switcher/releases/tag/v1.6.0).
2. Установите приложение.
3. Создайте или импортируйте DNS-профиль.
4. Выберите сетевой адаптер и примените профиль.
5. Используйте **Вернуть авто DNS**, когда статическая настройка больше не нужна.

Portable-вариант доступен как `DnsSwitcher-1.6.0-win-x64.zip`.

## Требования

- Windows x64;
- административные права для установки Agent и системных DNS/NRPT операций;
- .NET 10 SDK требуется только для сборки из исходников.

Установщик и portable-архив уже содержат .NET Desktop Runtime.

## Установка

Файлы [стабильной версии](https://github.com/Regstar2/dns-switcher/releases/tag/v1.6.0)

```text
DnsSwitcher-1.6.0-win-x64-setup.exe
DnsSwitcher-1.6.0-win-x64.zip
SHA256SUMS.txt
```

Перед запуском установщика можно сверить SHA-256 с `SHA256SUMS.txt` из того же релиза.

## Использование

Основные CLI-команды:

```text
profiles
adapters
status
apply <profile-id>
reset
test
test-sites
benchmark
health <...>
split-dns <...>
service <install|reinstall|uninstall|start|stop|status>
```

Для повседневной работы достаточно главного окна и меню в трее. Командная строка пригодится для диагностики и автоматизации.

## Конфигурация

Пользовательские данные хранятся в `data/`:

```text
data/
  config/
    app-preferences.json
    profiles.json
    tray-settings.json
    ui-settings.json
    dns-health-settings.json
    dns-health-state.json
    split-dns-rules.json
    update-state.json
  logs/
```

При обновлении установленной версии содержимое `data/config/` сохраняется. Если вы используете portable-версию, сохраните каталог `data/` при замене файлов приложения.

## Архитектура

```text
UI / CLI / Tray
       │
       ├──> DnsSwitcher.Core
       └──> DnsSwitcher.Infrastructure.Windows
                    ├── Windows DNS / NRPT / storage
                    ├── update delivery
                    └── Named Pipes ──> DnsSwitcher.Agent.Windows
```

Подробности: [`docs/architecture/architecture.md`](docs/architecture/architecture.md).

## Безопасность

- Приложение принимает ссылки на файлы релиза только по HTTPS из заданного репозитория GitHub.
- Перед запуском установщика DnsSwitcher сверяет его SHA-256 с контрольной суммой из того же релиза.
- В клиент обновлений не встроены токены GitHub.

## Приватность

Профили, настройки и журналы хранятся локально. Облачная учётная запись не нужна. Автоматическую проверку обновлений на GitHub можно отключить в настройках.

## Обновление

Проверить наличие новой версии можно вручную в настройках. Установщик обновляет приложение поверх предыдущей версии и сохраняет профили. Если вы пользуетесь portable-версией, перед заменой файлов скопируйте папку `data/` в безопасное место.

## Сборка

```powershell
dotnet restore DnsSwitcher.sln
dotnet build DnsSwitcher.sln -c Release --no-restore
dotnet test DnsSwitcher.sln -c Release --no-build
```

Installer:

```powershell
.\installer\build-installer.ps1 -Version 1.6.0 -Runtime win-x64
```

SDK закреплён в [`global.json`](global.json).

## Тестирование

Финальная версия прошла автоматические тесты и ручную Windows-проверку основных сценариев, включая DNS apply/reset, Agent, Health Failover, Split DNS, Tray customization, installer/portable, upgrade preservation, RU/EN и масштабирование интерфейса.

Планы и evidence: [`docs/testing/`](docs/testing/).

## Документация

- [Индекс документации](docs/README.md)
- [Архитектура](docs/architecture/architecture.md)
- [Release notes v1.6.0](docs/releases/v1.6.0.md)
- [DNS Health Failover](DNS_HEALTH_FAILOVER.md)
- [Split DNS](SPLIT_DNS.md)
- [Installer](INSTALLER_RELEASE.md)
- [Portable package](PORTABLE_RELEASE.md)
- [CHANGELOG](CHANGELOG.md)

## Ограничения

- поддерживается только Windows x64;
- Split DNS основан на NRPT и может обходиться приложениями с собственным DNS/DoH stack;
- точная минимальная версия Windows пока не закреплена отдельным project property.

## Лицензия

MIT — [`LICENSE.md`](LICENSE.md).
