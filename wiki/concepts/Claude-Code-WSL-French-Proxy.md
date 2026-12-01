---
type: concept
title: "Claude Code в WSL через французский прокси"
created: 2026-12-02
updated: 2026-12-02
tags:
  - infrastructure
  - wsl
  - network
  - security
status: developing
related:
  - "[[Workstation-Network-Outage-Diagnostic]]"
  - "[[index]]"
---

# Claude Code в WSL через французский прокси

## Задача

Запускать Claude Code в рабочей Ubuntu (WSL 2) только через разрешённый прокси
`78.24.248.211:3128`. Без изменений глобального firewall, настроек других
WSL-дистрибутивов, роутера и VPS. Без обхода сетевых ограничений и без прямого
выхода в случае отказа.

## Окружение

- Дистрибутив: Ubuntu, WSL 2, ядро `6.18.58.1-microsoft-standard-WSL2`, systemd 259.
- Пользователь `aatimoshenko`, `HOME=/home/aatimoshenko`.
- Рабочая папка: `/mnt/c/Users/aa.timoshenko/PycharmProjects/price-formation`.
- Прокси выдаёт сертификат Fortinet `CN=FG5H0E5819905862` (корпоративный MITM).

## Что проверено

- TCP и TLS до прокси проходят; без пароля прокси отвечает `407`.
- С паролем `api.ipify.org` возвращает `78.24.248.211`.
- Внутри изолированного сервиса: `via_proxy_ip=78.24.248.211`,
  `via_proxy_codes=200 200`, прямой запрос `direct=blocked`.
- Ограничение: BPF-фильтр на cgroup сервиса разрешает только TCP на
  `78.24.248.211:3128`; IPv6, UDP и прочие адреса отбрасываются.
- Windows Interop отключён частным `binfmt_misc`: файл с заголовком MZ даёт `ENOEXEC`.
- `TZ=Europe/Paris` даёт `CET +0100`; `HOME` и рабочая папка сохраняются.
- Отказ без защитного правила проверен отдельным прогоном (`no_filter_refused`).
- Терминал клиента настоящий (`tty=yes`), `/dev/shm` и базовые устройства доступны.

## Установка

- Версия по официальному манифесту: `2.1.333`.
- Клиент: `~/.local/share/claude/versions/2.1.333/claude`, режим `0500`, владелец `aatimoshenko`.
- SHA-256: `d8b4eb85b7df544a72d690779048ec5eff60c1475f00cdd4f73d0c473634967b`
  (совпадает с манифестом; размер 414 204 472 байта).
- Скачано внутри изолированного сервиса через прокси. Установщик `claude install`
  не запускался, клиент не исполнялся, `~/.claude` не создавался.
- Лаунчер: `~/.local/bin/claude` → `sudo -n python3 -I -B
  /usr/local/libexec/claude-wsl-egress/probe_service.py --launch "$HOME" "$PWD" -- "$@"`.
- Вспомогательные файлы: `/usr/local/libexec/claude-wsl-egress/`
  (`probe_service.py`, `egress_filter.py`, `proxy-ca.pem`, `launch_probe.sh`), root:root.
- Пароль прокси: `systemd-creds` с `--with-key=host`, файл
  `/etc/claude-wsl-egress/proxy.cred`, режим `0600`, root:root. Вводится один раз.
- Корневой сертификат Fortinet добавлен в `/usr/local/share/ca-certificates/fortinet-proxy.crt`
  и в системное хранилище (`update-ca-certificates`).

## Решения и почему

- Проверки владельцев файлов (системный CA, CA прокси) выполняются ДО входа
  в user namespace: внутри host root выглядит как UID 65534.
- Фильтр сравнивает заявленную длину IP-пакета с `__sk_buff.len`, а не читает
  последний байт: у пакетов с данными в страницах последний байт не читается
  линейно, из-за чего TCP не устанавливался (`final_byte_read_failed`).
- Пароль не попадает в argv, историю, логи и отчёт: скрытый ввод → `systemd-creds`
  → расшифровка только root → короткоживущий файл `0600` в приватном tmp сервиса.
- Учётные данные в `HTTPS_PROXY` кодируются percent-encoding: пароль содержит
  символы, ломающие URL.
- TLS прокси не берёт CA из переменных окружения — поэтому сертификат добавлен
  в системное хранилище WSL.

## Открытые вопросы

- Клиент ни разу не запускался (по условию задачи). Первый реальный запуск —
  за пользователем; при проблемах смотреть `BPF_counts` и коды `CONNECT`.
- `sudo -n` требует свежих учётных данных sudo: перед запуском нужен `sudo -v`
  либо отдельное правило sudoers (не создавалось).

## Откат

- `rm -rf ~/.local/share/claude`
- `rm -f ~/.local/bin/claude`
- `sudo rm -rf /usr/local/libexec/claude-wsl-egress`
- `sudo rm -rf /etc/claude-wsl-egress` (удаляет сохранённый пароль)
- `sudo rm -f /usr/local/share/ca-certificates/fortinet-proxy.crt && sudo update-ca-certificates --fresh`

Общий firewall, маршруты и настройки WSL не менялись, поэтому дополнительного
отката не требуют.
