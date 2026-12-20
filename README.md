# MTProto / Proxy AutoChecker

**FACTRON · Windows x64 · v4.2**

Проверка списков прокси в двух независимых режимах: **MTProto** для Telegram и **HTTP / SOCKS** для HTTP, HTTPS, SOCKS4 и SOCKS5.

[**Скачать для Windows**](../../releases/latest)

## Как пользоваться

1. В разделе **Assets** скачайте ZIP, полностью распакуйте и запустите **MTProto and Proxy AutoChecker.exe**. Папка с библиотеками должна оставаться рядом с EXE.
2. Выберите режим и список GitHub или свой TXT. Для HTTP/SOCKS указывайте схему и адрес, либо выберите нужный тип для строк с адресом и портом.
3. Нажмите **ПРОВЕРИТЬ**. Та же кнопка останавливает проверку, не очищая готовые результаты.
4. Иконки над таблицей копируют или сохраняют рабочие ссылки. В TXT одна ссылка на строку, без задержки. Вкладка MTProto также показывает QR для открытия прокси на телефоне.

## Интерфейс

![MTProto: результаты проверки](screenshots/mtproto.jpg)

![HTTP / SOCKS: проверка своего файла](screenshots/http-socks.jpg)

## Требования

Windows 10/11 x64. Python и Qt отдельно устанавливать не нужно. В режиме HTTP/SOCKS используется системный curl.exe. Задержка в этом режиме показывает время контрольного HTTPS-запроса, не ICMP-пинг.

Не используйте неизвестные прокси для паролей и личных данных. Списки [MTProto](https://github.com/kort0881/telegram-proxy-collector) и [Proxifly](https://github.com/proxifly/free-proxy-list) не входят в дистрибутив и загружаются отдельно.

[Сторонние компоненты](THIRD_PARTY_NOTICES.md) · [FACTRON](https://github.com/PWRFACTORYSPB)
