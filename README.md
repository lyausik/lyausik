# seyfertio Zapret

Портативный лаунчер для **Windows 10 и 11 x64**. Собирает управление Zapret 2, Telegram-прокси и профилями Xray в одном окне. Подбор стратегии, запуск и остановка компонентов, игровые пресеты и диагностика доступны прямо из интерфейса.

**[Скачать ZIP для Windows x64](https://github.com/lyausik/lyausik/releases/download/v1.1/seyfertio-Zapret-v1.1-windows-x64.zip)** · [Релиз v1.1 и SHA-256](https://github.com/lyausik/lyausik/releases/tag/v1.1) · [Сообщить о проблеме](https://github.com/lyausik/lyausik/issues/new)

## Быстрый старт

1. Скачайте `seyfertio-Zapret-v1.1-windows-x64.zip` и распакуйте архив целиком в локальную папку без кириллицы и синхронизации, например `C:\seyfertio-Zapret`. Оставьте папки `zapret/` и `tools/` рядом с `ZapretLauncher.exe`.
2. Запустите `ZapretLauncher.exe` из распакованной папки. Windows запросит права администратора для работы с сетевым драйвером и системными настройками.
3. Откройте **Обход** и нажмите **Подобрать**, чтобы проверить стратегии, или выберите стратегию вручную и включите её основной кнопкой. Проверьте нужный сайт или приложение.

## Что можно включить

| Вкладка | Для чего нужна |
| --- | --- |
| **Обход** | Выбор стратегии Zapret 2, проверка доступности Discord и YouTube, игровые пресеты. |
| **Сервисы** | Управление локальным Telegram-прокси и запуск отдельной утилиты Antigravity Bypass. Для Telegram включите прокси здесь, затем подключите к нему Telegram Desktop из меню TG WS Proxy. |
| **Прокси AI** | Профили Xray и запуск установленных Antigravity или Codex с прокси. |
| **Система** | Автозапуск, управление службой, диагностика и журнал. |

Для **Прокси AI** нужен свой сервер. Вставьте ссылку на сервер или конфигурацию Xray JSON, выберите нужные приложения, нажмите **Сохранить и применить**, затем **Включить**. Локальные адреса — HTTP `127.0.0.1:10809` и SOCKS5 `127.0.0.1:10808`. В режиме умной маршрутизации Windows через прокси направляются выбранные домены. Кнопка **Остановить всё** на вкладке **Сервисы** выключает запущенные компоненты.

## Что делает seyfertio

[@lyausik](https://github.com/lyausik) сопровождает Windows-лаунчер **seyfertio Zapret** и его портативную сборку. Вклад проекта — интерфейс `ZapretLauncher.exe`, интеграция и управление процессами, выбор пресетов, профили прокси, маршрутизация Windows и упаковка релизов. Лаунчер написан на C# с WPF. В этом релизе он доступен как готовый EXE.

### Сторонние компоненты

| В сборке | Откуда взято |
| --- | --- |
| `zapret/bin/winws2.exe` и библиотеки Zapret 2 | [bol-van/zapret2](https://github.com/bol-van/zapret2) |
| Windows-скрипты, стратегии и списки в `zapret/` | Основаны на [Flowseal/zapret-discord-youtube 2.0.0](https://github.com/Flowseal/zapret-discord-youtube/releases/tag/2.0.0). Диагностический скрипт также указывает на [dpi-checkers](https://github.com/hyperion-cs/dpi-checkers). |
| `WinDivert.dll` и `WinDivert64.sys` | [WinDivert](https://github.com/basil00/WinDivert) |
| `cygwin1.dll` | [Cygwin](https://cygwin.com/) |
| `tools/TgWsProxy.exe` | [Flowseal/tg-ws-proxy](https://github.com/Flowseal/tg-ws-proxy) |
| `tools/xray.exe` | [XTLS/Xray-core](https://github.com/XTLS/Xray-core) |
| `tools/antigravity-bypass.exe` | [LilXryak/antigravity-bypass-russia v3.2.1](https://github.com/LilXryak/antigravity-bypass-russia/releases/tag/v3.2.1), форк [vezlin1/antigravity-bypass-russia](https://github.com/vezlin1/antigravity-bypass-russia) |

Лицензии, исходники и история сторонних компонентов доступны в их проектах.

## Обновления и обратная связь

Новые сборки seyfertio публикуются в [GitHub Releases](https://github.com/lyausik/lyausik/releases). Для обновления остановите текущую сборку, распакуйте новый архив в отдельную папку и запустите лаунчер оттуда.

Если что-то не работает, [создайте issue](https://github.com/lyausik/lyausik/issues/new) и укажите версию релиза, версию Windows, вкладку или стратегию, шаги воспроизведения и текст ошибки. Перед публикацией удалите из лога адреса своих серверов, ссылки на прокси и учётные данные.
