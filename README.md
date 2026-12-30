<div align="center">
<img src="icon.png" width="92" alt="MiniFPS">

# MiniFPS 1.1

Разработчик — [Владимир Шитов](https://github.com/ShitovVladimir)

**Счётчик FPS и график частоты кадров поверх игры**

[Скачать для Windows x64](https://github.com/ShitovVladimir/MiniFPS/releases/download/v1.1.0/MiniFPS-1.1-Windows.zip) · [Все загрузки](https://github.com/ShitovVladimir/MiniFPS/releases/tag/v1.1.0)

<img src="settings.png" width="520" alt="Настройки MiniFPS для Windows с выбором угла экрана и цвета">

<img src="preview.png" width="270" alt="Пример панели MiniFPS в игре">
</div>

## Запуск в Windows 10 и 11 x64

1. Распакуйте архив целиком. Оставьте `PresentMon.exe` рядом с `MiniFPS.exe`.
2. Откройте `MiniFPS.exe`, выберите угол экрана и один из трёх цветов. Числа в окне настроек показаны для примера.
3. Нажмите **Запустить счётчик**, подтвердите запрос Windows на права администратора для сбора статистики и переключитесь в игру.

**Ctrl + Shift + F8** или двойной щелчок по значку в трее скрывает и возвращает панель. Щёлкните правой кнопкой, чтобы изменить цвет, переместить панель или выйти.

График показывает последние пять секунд. MiniFPS измеряет частоту отправки кадров активным приложением за последние 0,85 секунды. Она может отличаться от частоты вывода на экран. Без данных панель скрывается. Если игра перекрывает её, попробуйте оконный режим без рамки.

## Другие платформы

На скриншотах показана версия для Windows. Интерфейс и способ измерения зависят от платформы.

| Загрузка | Как работает |
| --- | --- |
| [Linux](https://github.com/ShitovVladimir/MiniFPS/releases/download/v1.1.0/MiniFPS-1.1-Linux.zip) | Скрипт запуска игры через MangoHud. Для графического выбора игры нужен zenity. |
| [macOS](https://github.com/ShitovVladimir/MiniFPS/releases/download/v1.1.0/MiniFPS-1.1-macOS.zip) | Скрипт запуска игры с системной панелью Metal Performance HUD. |
| [Веб-игры](https://github.com/ShitovVladimir/MiniFPS/releases/download/v1.1.0/MiniFPS-1.1-Web.zip) | Откройте MiniFPS.html и создайте закладку. На телефоне работает без ПК в совместимых браузерах. Измеряет частоту вызовов браузера на странице игры. |
| [Android, iPhone и iPad](https://github.com/ShitovVladimir/MiniFPS/releases/download/v1.1.0/MiniFPS-1.1-Mobile.zip) | Диагностика с компьютера через Python. Для Android нужен adb, для iOS и iPadOS — инструменты разработчика. Режим iOS экспериментальный и показывает частоту всего экрана. В архиве нет APK или IPA. |
| [Все платформы](https://github.com/ShitovVladimir/MiniFPS/releases/download/v1.1.0/MiniFPS-1.1-All.zip) | Общий архив с инструкциями. |

## Проверка и компоненты

[Контрольные суммы SHA-256](https://github.com/ShitovVladimir/MiniFPS/releases/download/v1.1.0/SHA256SUMS.txt) доступны для каждого архива. MiniFPS не подписан цифровой подписью.

Версия для Windows использует [PresentMon 2.6.1](https://github.com/GameTechDev/PresentMon/releases/tag/v2.6.1) и проверяет его SHA-256 перед запуском. [Лицензия PresentMon](PresentMon-LICENSE.txt).

Проверены расчёт FPS на тестовых данных и панель Windows. Скрипты Linux и macOS проверены с имитацией запуска, мобильная диагностика — на тестовых данных. Работа в реальных играх и на физических мобильных устройствах ещё не проверена.
