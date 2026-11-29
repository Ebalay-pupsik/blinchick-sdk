# 🥞 BLINCHIK SDK

**Универсальный полиглот-рантайм, нативный 2D/3D игровой движок-язык и формат файлов `.blinchick`**, позволяющий писать код на 13+ языках, смешивать их в одном файле, создавать игры на собственном декларативном языке и упаковывать проекты с моделями и текстурами в один автономный файл для **Windows, macOS и Linux**⋆

---

## ✨ Возможности

* **Собственный игровой язык (`@lang: game`)** — декларативный 2D/3D движок в стиле Unreal Engine (`world`, `entity`, `scene`, `on_start`, `on_update`, `on_collide`), который компилируется в нативный машинный код C++⋆
* **Упаковка 2D/3D-игр в один файл (`blinchick pack`)** — собирает код, модули, 3D-модели (`.glb`, `.obj`), текстуры (`.png`, `.jpg`) и звуки в единый `.blinchick` бандл⋆
* **Модульные импорты (`@import`)** — подключение других `.blinchick` файлов и игровых сущностей в один проект⋆
* **Мульти-блинчик (Multi-Stack)** — комбинирование разных языков в одном файле через блоки `<<<язык ... >>>` и общий мост `blinchick` для обмена переменными⋆
* **Автоопределение и явное указание языка** — разбор синтаксиса на лету или выбор через `@lang:` / `#lang`⋆
* **Всё включено в установщики** — каждый установщик автоматически прописывает `blinchick` в `PATH`, добавляет расширение подсветки синтаксиса для VS Code и сохраняет полный справочник `BLINCHIK_GUIDE.txt`⋆

---

## 🛠 Поддерживаемые языки

| Язык | Теги (`@lang:` / `<<<>>>`) | Компилятор / Рантайм в системе |
| :--- | :--- | :--- |
| **Game DSL** | `game`, `engine`, `3d`, `2d` | Нативный C++ (`g++` / `clang++` / `cl.exe`) |
| **Python** | `python`, `py` (по умолчанию) | `python` / `python3` |
| **C++** | `cpp`, `c++` | `g++` (MinGW/GCC), `clang++`, `cl.exe` |
| **C** | `c` | `gcc`, `clang`, `cl.exe` |
| **C#** | `csharp`, `cs`, `c#` | `dotnet`, `csc.exe`, `mcs` + `mono` |
| **JavaScript** | `javascript`, `js`, `node` | `node` (Node.js) |
| **TypeScript** | `typescript`, `ts` | `ts-node` или `tsc` + `node` |
| **Rust** | `rust`, `rs` | `rustc` |
| **Go** | `go`, `golang` | `go` |
| **PowerShell** | `powershell`, `ps1`, `ps` | `powershell` / `pwsh` |
| **Bash / Shell** | `bash`, `sh`, `shell` | `bash` / `sh` |
| **PHP** | `php` | `php` |
| **Ruby** | `ruby`, `rb` | `ruby` |
| **Lua** | `lua` | `lua` |
| **Web / 3D HTML** | `web`, `html` | Системный браузер |

---

## 🚀 Установка

### Windows
Запустите **`BlinchickSetup.msi`** — откроется мастер установки Windows, который:
* Установит движок и пропишет его в системный `PATH`⋆
* Назначит иконки и запуск `.blinchick` по двойному клику⋆
* Установит расширение подсветки синтаксиса в VS Code и добавит ярлык на справочник **`BLINCHIK_GUIDE.txt`** в меню «Пуск»⋆

### Linux и macOS
Откройте терминал и запустите **`BlinchickSetup.sh`**:
```bash
sudo bash BlinchickSetup.sh
```
Скрипт добавит `blinchick` в глобальный `PATH` (`/usr/local/bin`), установит расширение в VS Code и сохранит справочник `BLINCHIK_GUIDE.txt`⋆

---

## 💻 Команды терминала (CLI)

```bash
blinchick game.blinchick                        # Запуск скрипта или 2D/3D игры
blinchick test.blinchick arg1 arg2              # Запуск с аргументами командной строки
blinchick pack ./MyGameFolder MyGame.blinchick  # Упаковка всей игры и ассетов в 1 файл
```

---

## 🎮 Примеры кода

### 1. Игра на языке Blinchick (`@lang: game`)
```blinchick
@lang: game
@import "entities/player.blinchick"

world "BlinchickJump2D" {
    mode: 2D
    width: 1280
    height: 720
    sky: #0F172A
    gravity: 16.0
}

entity Platform {
    sprite: rect(240, 24)
    color: #3B82F6
    collider: box(240, 24)
    physics: static
}

scene Level1 {
    spawn("Platform", (100, 550))
    spawn("Player", (120, 400))
}
```

### 2. Мульти-блинчик и общий мост данных (`super.blinchick`)
```blinchick
<<<python
import blinchick
blinchick.set("player", "Pupsik")
blinchick.set("score", 9500)
>>>

<<<js
const blinchick = require('./blinchick');
console.log(blinchick.get("player"), blinchick.get("score"));
>>>

<<<cpp
#include <iostream>
int main() {
    std::cout << "Native C++ layer executed!" << std::endl;
    return 0;
}
>>>
```

---

## 📦 Состав репозитория

```text
Blincshick-sdk/
├── BlinchickSetup.msi
├── BlinchickSetup.sh
└── README.md
```
