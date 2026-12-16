# seyfertio Zapret

Портативный лаунчер для **Windows, macOS и Linux**. Управляет обходом DPI, локальным Telegram-прокси и профилями Xray. Доступные функции зависят от платформы.

## Скачать v1.2

| Платформа | Архив |
| --- | --- |
| Windows 10 и 11 x64 | [ZIP для Windows](https://github.com/lyausik/lyausik/releases/download/v1.2/seyfertio-Zapret-v1.2-windows-x64.zip) |
| macOS · Apple Silicon и Intel | [ZIP Universal](https://github.com/lyausik/lyausik/releases/download/v1.2/seyfertio-Zapret-macos-universal.zip) |
| Linux x86_64 | [TAR.GZ для Linux x64](https://github.com/lyausik/lyausik/releases/download/v1.2/seyfertio-Zapret-linux-x64.tar.gz) |
| Linux ARM64 | [TAR.GZ для Linux ARM64](https://github.com/lyausik/lyausik/releases/download/v1.2/seyfertio-Zapret-linux-arm64.tar.gz) |

[Описание релиза и SHA-256](https://github.com/lyausik/lyausik/releases/tag/v1.2) · [Сообщить о проблеме](https://github.com/lyausik/lyausik/issues/new)

## Быстрый старт

### Windows


1. Скачайте `seyfertio-Zapret-v1.2-windows-x64.zip` и распакуйте архив целиком в локальную папку без кириллицы и синхронизации, например `C:\seyfertio-Zapret`. Оставьте папки `zapret/` и `tools/` рядом с `ZapretLauncher.exe`.
2. Запустите `ZapretLauncher.exe` из распакованной папки. Windows запросит права администратора для работы с сетевым драйвером и системными настройками.
3. Откройте **Обход** и нажмите **Подобрать**, чтобы проверить стратегии, или выберите стратегию вручную и включите её основной кнопкой. Проверьте нужный сайт или приложение.

### macOS

Распакуйте ZIP целиком и запустите `install-macos.command` из распакованной папки. Скрипт предложит скопировать сборку в `/Applications/seyfertio-Zapret` или открыть приложение из текущей папки. Для запуска из текущей папки ответьте `n` на вопрос о копировании. Оставьте `tools/` и `zapret/` рядом с `seyfertio Zapret.app`.

### Linux

Распакуйте TAR.GZ для своей архитектуры, перейдите в распакованную папку и выполните `./start.sh`. Чтобы использовать режим `nfqws2` с системными правилами фильтрации, запустите `./start.sh --root`. Команды установки и запуска без графического интерфейса описаны в `README.txt` внутри архива.

Сборки для macOS и Linux включают Xray. TG WS Proxy входит в архивы для macOS и Linux x64.

## Вкладки лаунчера Windows

| Вкладка | Для чего нужна |
| --- | --- |
| **Обход** | Выбор стратегии Zapret 2, проверка доступности Discord и YouTube, игровые пресеты. |
| **Сервисы** | Управление локальным Telegram-прокси и запуск отдельной утилиты Antigravity Bypass. Для Telegram включите прокси здесь, затем подключите к нему Telegram Desktop из меню TG WS Proxy. |
| **Прокси AI** | Профили Xray и запуск установленных Antigravity или Codex с прокси. |
| **Система** | Автозапуск, управление службой, диагностика и журнал. |

Для **Прокси AI** нужен свой сервер. Вставьте ссылку на сервер или конфигурацию Xray JSON, выберите нужные приложения, нажмите **Сохранить и применить**, затем **Включить**. Локальные адреса — HTTP `127.0.0.1:10809` и SOCKS5 `127.0.0.1:10808`. В режиме умной маршрутизации Windows через прокси направляются выбранные домены. Кнопка **Остановить всё** на вкладке **Сервисы** выключает запущенные компоненты.

## Что делает seyfertio

[@lyausik](https://github.com/lyausik) сопровождает лаунчер **seyfertio Zapret**, интеграцию сетевых утилит и портативные сборки. Версия для Windows написана на C# с WPF. Лаунчер для macOS и Linux написан на Go, с интерфейсом в браузере.

### Сторонние компоненты

| В сборке | Откуда взято |
| --- | --- |
| `zapret/bin/winws2.exe` и библиотеки Zapret 2 | [bol-van/zapret2](https://github.com/bol-van/zapret2) |
| `nfqws2` в Linux | [bol-van/zapret2](https://github.com/bol-van/zapret2) |
| `tpws` в macOS и Linux | [bol-van/zapret](https://github.com/bol-van/zapret) |
| SpoofDPI в macOS | [xvzc/SpoofDPI](https://github.com/xvzc/SpoofDPI) |
| Windows-скрипты, стратегии и списки в `zapret/` | Основаны на [Flowseal/zapret-discord-youtube 2.0.0](https://github.com/Flowseal/zapret-discord-youtube/releases/tag/2.0.0). Диагностический скрипт также указывает на [dpi-checkers](https://github.com/hyperion-cs/dpi-checkers). |
| `WinDivert.dll` и `WinDivert64.sys` | [WinDivert](https://github.com/basil00/WinDivert) |
| `cygwin1.dll` | [Cygwin](https://cygwin.com/) |
| TG WS Proxy | [Flowseal/tg-ws-proxy](https://github.com/Flowseal/tg-ws-proxy) |
| Xray | [XTLS/Xray-core](https://github.com/XTLS/Xray-core) |
| `tools/antigravity-bypass.exe` | [LilXryak/antigravity-bypass-russia v3.2.1](https://github.com/LilXryak/antigravity-bypass-russia/releases/tag/v3.2.1), форк [vezlin1/antigravity-bypass-russia](https://github.com/vezlin1/antigravity-bypass-russia) |
| Antigravity Bypass в macOS и Linux | [vezlin1/antigravity-bypass-russia v3.2.1](https://github.com/vezlin1/antigravity-bypass-russia/releases/tag/v3.2.1) |

Лицензии, исходники и история сторонних компонентов доступны в их проектах.

## Обновления и обратная связь

Новые сборки seyfertio публикуются в [GitHub Releases](https://github.com/lyausik/lyausik/releases). Для обновления остановите текущую сборку, распакуйте новый архив в отдельную папку и запустите лаунчер оттуда.

Если что-то не работает, [создайте issue](https://github.com/lyausik/lyausik/issues/new) и укажите версию релиза, версию ОС, архитектуру, вкладку или стратегию, шаги воспроизведения и текст ошибки. Перед публикацией удалите из лога адреса своих серверов, ссылки на прокси и учётные данные.
