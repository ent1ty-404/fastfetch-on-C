<div align="center">

# ⚡ Fastfetch on C

**Минималистичная и молниеносная утилита для мониторинга системы, написанная на чистом C.**

[![Language](https://img.shields.io/badge/Language-C-blue.svg)](https://en.wikipedia.org/wiki/C_(programming_language))
[![Platform](https://img.shields.io/badge/Platform-Arch_Linux-1793D1?logo=arch-linux&logoColor=white)]()
[![Version](https://img.shields.io/badge/Version-1.0-green.svg)]()
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

</div>

---



## Демонстрация



```text
CPU: Intel(R) Core(TM) i5-10400F CPU @ 2.90GHz
RAM: 23.36 GB
GPU: NVIDIA GeForce RTX 3050
Distro: Arch Linux
User: arch-enti
Shell: fish
Disk(/): 166.77 GiB / 467.91 GiB (36%)
EFI: 152.87 MiB / 487.00 MiB (31%)
WM/DE: Hyprland
Monitor: Xiaomi Corporation P27FBB-RGGL 5275600000663
Mode: 1920x1080@165.00200
Kernel: 7.2.11-arch1-1
Uptime: 1 hours, 28 mins
```

## 🚀 Установка и запуск

Для сборки вам потребуется компилятор **GCC** (стандартный для Linux).

**1. Клонируйте репозиторий:**
```bash
git clone https://github.com/ent1ty-404/fastfetch-on-C.git
cd fastfetch-on-C
```

**2. Скомпилируйте исходный код:**
```bash
gcc fastfetch-on-c.c -o fastfetch-on-c
```

**3. Запустите утилиту:**
```bash
./fastfetch-on-c
```

## ⚠️ Требования и совместимость

> [!IMPORTANT]
> Проект разрабатывается и тестируется **исключительно** в среде **Arch Linux** с оконным менеджером **Hyprland**.

> [!WARNING]
> Для работы функции `GPU()` **обязательна** видеокарта **NVIDIA** и наличие утилиты `nvidia-smi`. На системах с Intel/AMD или без проприетарных драйверов NVIDIA этот блок выведет ошибку.
>
> Для работы функции `Monitor()` требуется активная сессия **Hyprland** (используется команда `hyprctl`).

---
<div align="center">
  <i>Если тебе понравился проект, поставь звезду ⭐ на GitHub!</i>
</div>
