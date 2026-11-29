# Huginn

## How it works (the two .exe thing) (☆ω☆)

* **huginn_daemon.exe** : Start it once, forget it exists.
* **huginn.exe** : the window. Shows you every open app with numbers, you press a number, done. You can also just double-click the tray icon.

## Features

* *Unix part isn't done yet* <(＿　＿)>
* music mode: album art (from iTunes) & a song timer
* notices when the song changes all by itself
* daemon hides in the tray, no console windows, promise (￣▽￣)

## Installation

### Pre-compiled
 * check [releases](https://github.com/adiyn/Huginn/releases) (～￣▽￣)～

## Building from source

  **Requirements for windows :** I recommend [w64devkit](https://github.com/skeeto/w64devkit) but ig u can do whatever u want (￣▽￣)

  ```bash
    > git clone https://github.com/adiyn/Huginn Huginn/
    > cd Huginn
    > make
  ```

### Roadmap
 * fix timer not updating
 * fix parsing of window / itunes request fallback to other api if inacurate
 * unix version (todo)

### License

See LICENSE for more information.

### Author

  * adiyn
### AI
  * used for debugging and understanding the Win32 C/C++ API, so there's like 2 or 3 functions i made with AI here (pls don't hate me)

# ₍ᐢ. .ᐢ₎ ₊˚⊹
