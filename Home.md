## Установка
**Для установки данного репозитория вам необходимо:**
### Windows
1. Клонировать репозиторий командой `git clone https://github.com/ponfertato/Minecraft-Stuff.git` в удобное для вас место
2. Удалить оригинальные папки по пути `<ПУТЬ К ПАПКЕ MINECRAFT>\.minecraft` (папки _config_, _mods_, _resourcepacks_ и _shaderpacks_)
2. Создать символьный ссылки на папки:
  *  _config_: `mklink /D <ПУТЬ К ПАПКЕ MINECRAFT>\.minecraft\config <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>\config`
  *  _mods_: `mklink /D <ПУТЬ К ПАПКЕ MINECRAFT>\.minecraft\mods <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>\mods`
  *  _resourcepacks_: `mklink /D <ПУТЬ К ПАПКЕ MINECRAFT>\.minecraft\resourcepacks <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>\resourcepacks`
  *  _shaderpacks_: `mklink /D <ПУТЬ К ПАПКЕ MINECRAFT>\.minecraft\shaderpacks <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>\shaderpacks`
  *  _texturepacks_: `mklink /D <ПУТЬ К ПАПКЕ MINECRAFT>\.minecraft\texturepacks <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>\texturepacks`

### Linux
#### Flatpak
1. Клонировать репозиторий командой `git clone https://github.com/ponfertato/Minecraft-Stuff.git` в удобное для вас место
2. Удалить оригинальные папки по пути `<ПУТЬ К ПАПКЕ MINECRAFT>\.minecraft` (папки _config_, _mods_, _resourcepacks_ и _shaderpacks_)
> П.С. к примеру для Flatpak версии PrismLauncher этот путь _/home/<ИМЯ ПОЛЬЗОВАТЕЛЯ>/.var/app/org.prismlauncher.PrismLauncher/data/PrismLauncher/instances/1.20.X/.minecraft_
2. Создать символьный ссылки на папки:
  *  _config_: `ln -s <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>\config <ПУТЬ К ПАПКЕ MINECRAFT>\.minecraft `
  *  _mods_: `ln -s <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>\mods <ПУТЬ К ПАПКЕ MINECRAFT>\.minecraft`
  *  _resourcepacks_: `ln -s <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>\resourcepacks <ПУТЬ К ПАПКЕ MINECRAFT>\.minecraft `
  *  _shaderpacks_: `ln -s <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>\shaderpacks <ПУТЬ К ПАПКЕ MINECRAFT>\.minecraft`
  *  _texturepacks_: `ln -s <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>\texturepacks <ПУТЬ К ПАПКЕ MINECRAFT>\.minecraft`

**ВАЖНО!** Если ваш репозиторий находится не внутри контейнера вам необходимо выдать разрешение на использование папки вручную!!!

***

**Подробнее о наполнении вы можете прочитать на странице [Моды](https://github.com/ponfertato/Minecraft-Stuff/wiki/Mods)**