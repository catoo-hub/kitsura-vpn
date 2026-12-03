<div align="center">

  ![Kitsura VPN Background](./src-tauri/images/background.png)

  <h1>
    <img src="./src-tauri/icons/icon.png" alt="Kitsura VPN" width="64" />
    Kitsura VPN
  </h1>

  <p>
    <strong>A desktop proxy client built with Rust & <a href="https://github.com/tauri-apps/tauri">Tauri</a></strong><br>
    Fork of <a href="https://github.com/clash-verge-rev/clash-verge-rev">Clash Verge Rev</a>
  </p>

  <p>
    <a href="https://github.com/catoo-hub/kitsura-vpn/releases">
      <img src="https://img.shields.io/github/v/release/catoo-hub/kitsura-vpn?style=for-the-badge&logo=github" alt="Latest Release">
    </a>
    <a href="https://github.com/catoo-hub/kitsura-vpn/blob/main/LICENSE">
      <img src="https://img.shields.io/github/license/catoo-hub/kitsura-vpn?style=for-the-badge" alt="License">
    </a>
    <a href="https://github.com/catoo-hub/kitsura-vpn/stargazers">
      <img src="https://img.shields.io/github/stars/catoo-hub/kitsura-vpn?style=for-the-badge&logo=star" alt="Stars">
    </a>
  </p>

</div>

[English](README.md) · [Русский](README-RU.md)

## О проекте

Kitsura VPN — десктопный прокси-клиент на основе [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev). Интерфейс написан на React / TypeScript, десктопная часть — на Rust / Tauri 2; прокси-ядро — [Mihomo](https://github.com/MetaCubeX/mihomo).

Репозиторий содержит адаптацию исходного проекта для Kitsura. Унаследованные возможности Clash Verge Rev и Mihomo не являются самостоятельными реализациями Kitsura. Благодарности исходным авторам и лицензия GPL сохраняются.

## Возможности

- Управление профилями и подписками, выбор прокси и редактирование правил.
- Системный прокси и TUN через ядро и интеграцию со службой.
- Светлая/тёмная темы, переводы интерфейса и редактор конфигураций Monaco.
- Резервное копирование и синхронизация через WebDAV.

## Установка и статус

Выберите подходящий пакет в [релизах](https://github.com/catoo-hub/kitsura-vpn/releases). Основная платформа — Windows. В исходниках есть интеграции Linux и macOS, но наличие кода не гарантирует готовые пакеты или проверенную поддержку каждой платформы и архитектуры.

Нужна собственная конфигурация прокси или подписка. Учётные данные сервиса не включены.

## Разработка

Нужны **Node.js 22** (как в release workflow), **pnpm 9.13.2** (`packageManager`), актуальный стабильный **Rust** и нативные зависимости Tauri 2 для вашей ОС. Требования к платформам описаны в [CONTRIBUTING.md](CONTRIBUTING.md).

```sh
git clone https://github.com/catoo-hub/kitsura-vpn.git
cd kitsura-vpn
pnpm install --frozen-lockfile
pnpm run prebuild
pnpm dev
```

`prebuild` скачивает ядра и ресурсы платформы в генерируемые каталоги; нужны сеть и рабочий `rustc`. Перед запуском в ограниченном окружении изучите `scripts/prebuild.mjs`. `pnpm dev` запускает Tauri-приложение, а `pnpm run web:dev` — только Vite frontend.

Доступные проверки и сборки из `package.json`:

```sh
pnpm run web:build
pnpm run format:check
pnpm run clippy
pnpm build
```

`web:build` проверяет TypeScript и собирает frontend. `clippy` проверяет Rust и требует подготовленных нативных ресурсов. `build` создаёт пакет для текущей платформы. Для кросс-компиляции нужны соответствующие target и инструменты; скриптов `build:windows`, `build:linux`, `build:macos` нет.

## Структура и конфигурация

- `src/`: React-интерфейс, состояние, переводы и вызовы desktop API.
- `src-tauri/src/`: Rust-команды, профили, настройки прокси и интеграция со службой.
- `src-tauri/tauri.conf.json`: настройки сборки и пакета.
- `scripts/`: подготовка ресурсов и инструменты выпуска.
- `.github/workflows/`: проверки и сборка пакетов.

Для обычной разработки `.env` в репозитории не нужен. Подпись и выпуск используют отдельные секреты: не добавляйте ключи подписи, токены и настоящие URL подписок в Git. Локальные варианты `.env` исключены.

## Благодарности и лицензия

- [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev) и [Clash Verge](https://github.com/zzzgydi/clash-verge): исходное приложение.
- [Tauri](https://github.com/tauri-apps/tauri) и [Vite](https://github.com/vitejs/vite): инструменты desktop и frontend.
- [Mihomo](https://github.com/MetaCubeX/mihomo) и [Clash](https://github.com/Dreamacro/clash): прокси-технологии.
- [Clash for Windows](https://github.com/Fndroid/clash_for_windows_pkg): источник идей для upstream.

[Лицензия GPL-3.0](LICENSE) · [Участие в разработке](CONTRIBUTING.md) · [Telegram](https://t.me/kitsuravpn)
