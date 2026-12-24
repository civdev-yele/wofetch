# wofetch

Маленькая утилита на C++11: показывает информацию о системе рядом с цветной ASCII-картинкой. Windows и Linux, без сторонних библиотек.

## Возможности

- пользователь, хост, ОС, ядро, аптайм, CPU, RAM, диск (в Linux ещё shell)
- тема выбирается по ОС или вручную
- картинки лежат в `logos.txt`, их можно менять без пересборки

## Установка

Нужны CMake 3.15+ и компилятор C++11.

### Linux

```sh
# Debian, Ubuntu, Mint: sudo apt install g++ cmake
# Fedora:               sudo dnf install gcc-c++ cmake
# Arch:                 sudo pacman -S gcc cmake
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
sudo cmake --install build
wofetch
```

### Windows

```powershell
cmake -S . -B build
cmake --build build --config Release
cmake --install build --config Release --prefix "$env:LOCALAPPDATA\wofetch"
```

Добавьте `%LOCALAPPDATA%\wofetch\bin` в `PATH`, откройте новый терминал и введите `wofetch`.

## Использование

```sh
wofetch
wofetch --theme amber
```

Подробнее: [docs/GUIDE.md](docs/GUIDE.md).
