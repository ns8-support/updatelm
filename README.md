<p align="center">
  <img src="icon.png" alt="Управление ЛМ ЧЗ" width="120">
</p>

<h1 align="center">Управление ЛМ ЧЗ</h1>

<p align="center">
  Десктопное приложение для управления парком серверов системы маркировки<br>
  <strong>«Честный Знак»</strong> (Локальный Модуль)
</p>

<p align="center">
  <img src="https://img.shields.io/badge/OS-Windows_10_|_11-blue?style=for-the-badge&logo=windows" alt="Windows">
  <img src="https://img.shields.io/badge/Arch-x64-2d8e4e?style=for-the-badge" alt="x64">
  <img src="https://img.shields.io/github/v/release/ns8-support/updatelm?style=for-the-badge&label=Release&color=orange" alt="Release">
  <img src="https://img.shields.io/github/downloads/ns8-support/updatelm/total?style=for-the-badge&label=Downloads&color=brightgreen&logo=github" alt="Downloads">
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="MIT">
</p>

<p align="center">
  <a href="#-скачать"><strong>⬇️ Скачать</strong></a> ·
  <a href="#-установка"><strong> Установка</strong></a> ·
  <a href="#-возможности"><strong>✨ Возможности</strong></a> ·
  <a href="#-быстрый-старт"><strong>🚀 Быстрый старт</strong></a>
</p>

---

##  Скачать

| Файл | Сборщик | Когда использовать |
|------|---------|-------------------|
| [`updatelm-setup.exe`](../../releases/latest) | **PyInstaller** | Стандартная сборка. Рекомендуется в большинстве случаев |
| [`updatelm-setup-nuitka.exe`](../../releases/latest) | **Nuitka** | Машинный код. Быстрее запуск, меньше размер |

>  Все файлы доступны в разделе [**Releases**](../../releases)

---

## 📦 Установка

### Системные требования

- **ОС:** Windows 10 / 11 (64-bit)
- **Python:** ❌ не требуется
- **Права:** пользовательские (администратор опционален)

### Процесс установки

```
1. Скачайте updatelm-setup.exe
         ↓
2. Запустите установщик
         ↓
3. Выберите папку (по умолчанию: C:\Program Files\Управление ЛМ ЧЗ\)
         ↓
4. Отметьте «Создать ярлык на рабочем столе» (опционально)
         ↓
5. Нажмите «Установить» → Готово!
```

После установки приложение доступно через:
- 🖥️ Ярлык на рабочем столе
- 📋 Меню **Пуск** → **Управление ЛМ ЧЗ**

### Удаление

Стандартным способом Windows:
- **Панель управления** → Программы и компоненты → **Управление ЛМ ЧЗ** → Удалить
- Или через ярлык в меню Пуск: **Удалить Управление ЛМ ЧЗ**

---

## ✨ Возможности

### 🖥️ Управление серверами

Централизованный мониторинг всех серверов ЛМ ЧЗ в одной таблице:

| Данные | Описание |
|--------|----------|
| 🔗 SSH-статус | Статус подключения к серверу |
| 📦 Версия модуля | Установленная версия ЛМ ЧЗ |
| 🏢 ИНН | ИНН организации в конфигурации |
| 🌐 Интернет | Наличие подключения к интернету |
| ️ Обновление | Индикатор доступного обновления |

### 🔐 Гибкая авторизация

Два типа подключения к серверам:
- **🔒 По паролю** — стандартная SSH-авторизация
- **🔑 По SSH-ключу** — RSA-ключ с опциональным passphrase

### 📊 Централизованные операции

- **⬇️ Установить ЛМ ЧЗ** — на один или все серверы сразу
- **🔄 Обновить ЛМ ЧЗ** — автоматическое обновление до актуальной версии
- **✏️ Изменить ИНН** — с автоматическим перезапуском сервиса

###  Проверка кодов маркировки

Два режима проверки кодов (КИ):

| Режим | Через | Когда использовать |
|-------|-------|-------------------|
| **Онлайн** | CDN `cdn.crpt.ru` | Есть доступ к API «Честный Знак» |
| **Офлайн** | Локальный модуль на сервере | Нет прямого доступа к CDN |

### 🔄 Автообновление

Приложение само проверяет новые версии через GitHub Releases и предлагает обновиться одним кликом.

### 🎨 Темы оформления

- ️ Светлая тема
- 🌙 Тёмная тема

---

## 🚀 Быстрый старт

### 1️⃣ Добавьте первый сервер

Откройте вкладку **🖥️ Серверы** → заполните форму:

```
Тип:        password
Название:   Сервер Москва-1
IP:         192.168.1.10
Порт:       22
Логин:      admin
Пароль:     ********
```

Нажмите **➕ Добавить**. Сервер появится в таблице.

### 2️⃣ Проверьте все серверы

Нажмите **🔄 Проверить все** — приложение подключится к каждому серверу и покажет статус, версию ЛМ ЧЗ, ИНН и наличие интернета.

### 3️⃣ Установите или обновите ЛМ ЧЗ

- **️ Установить все** — устанавливает ЛМ ЧЗ на все серверы
- **🔄 Обновить ЛМ все** — обновляет до последней версии

### 4️ Проверьте код маркировки

Перейдите на вкладку **🔍 Проверка кодов**:
1. Выберите режим (Онлайн / Офлайн)
2. Вставьте код маркировки (КИ)
3. Нажмите **Проверить**

Результат покажет статус кода: найден, верифицирован, заблокирован, продан.

---

## ️ Настройки

Вкладка **️ Настройки**:

| Параметр | Описание |
|----------|----------|
| **Автопроверка обновлений** | Поиск новых версий при запуске |
| **URL загрузки ЛМ ЧЗ** | Адрес для скачивания deb-пакета |
| **Ручная версия ЛМ** | Если автоопределение не работает |
| **Тема оформления** | Светлая / Тёмная |
| **Системный keyring** | Безопасное хранение паролей в Windows Credential Manager |

---

## 🔒 Безопасность

| Мера | Реализация |
|------|-----------|
| Хранение паролей | Windows Credential Manager (keyring) |
| SSH-авторизация | Поддержка RSA-ключей с passphrase |
| Защита от инъекций | Экранирование всех shell-аргументов (`shlex.quote`) |
| Обновления | Только с официального GitHub, проверка доступности |
| Сетевое общение | HTTPS для всех запросов |
| SSH host keys | WarningPolicy — предупреждение о неизвестных ключах |

---

## ️ Технологии

```
┌─────────────────────────────────────────┐
│            Управление ЛМ ЧЗ             │
├──────────┬──────────┬───────────────────┤
│  GUI     │  Backend │  Сборка           │
│ tkinter  │ Paramiko │ PyInstaller       │
│   + ttk  │          │ Nuitka            │
│          │          │ Inno Setup 6      │
├──────────┴─────────────────────────────┤
│  Python 3.11  ·  Windows x64            │
│  GitHub Actions (CI/CD)                 │
└─────────────────────────────────────────┘
```

---

##  После установки

```
C:\Program Files\Управление ЛМ ЧЗ\
├── updatelm.exe            ← Исполняемый файл
├── Uninstall.exe           ← Деинсталлятор
├── settings.json           ← Настройки приложения
└── servers.json            ← Список серверов

%TEMP%\lm_app.log           ← Лог-файл
```

---

## 📄 Лицензия

```
MIT License

Copyright (c) ns8-support

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

---

<p align="center">
  <sub>Разработано для системы маркировки <strong>«Честный Знак»</strong> 🇷🇺</sub>
</p>

<p align="center">
  <a href="https://github.com/ns8-support/updatelm/releases">
    <img src="https://img.shields.io/badge/Download-Latest_Release-brightgreen?style=for-the-badge&logo=github&labelColor=2d8e4e" alt="Download Latest Release">
  </a>
</p>
