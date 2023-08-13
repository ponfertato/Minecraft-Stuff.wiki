## Установка
**Для установки данного репозитория вам необходимо:**
1. Клонировать репозиторий командой `git clone https://github.com/ponfertato/Minecraft-Stuff.git` в удобное для вас место
2. Удалить оригинальные папки по пути `<ПУТЬ К ПАПКЕ MINECRAFT>\.minecraft` (папки _config_ и _mods_)
2. Создать символьный ссылки на папки:
  *  _config_: `mklink /D <ПУТЬ К ПАПКЕ MINECRAFT>\.minecraft\config <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>\config`
  *  _mods_: `mklink /D <ПУТЬ К ПАПКЕ MINECRAFT>\.minecraft\mods <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>\mods`

### Linux
#### Flatpak
1. Клонировать репозиторий командой `git clone https://github.com/ponfertato/Minecraft-Stuff.git` в удобное для вас место
2. Удалить оригинальные папки по пути `<ПУТЬ К ПАПКЕ MINECRAFT>\.minecraft` (папки _config_ и _mods_)
> П.С. к примеру для Flatpak версии PrismLauncher этот путь _/home/<ИМЯ ПОЛЬЗОВАТЕЛЯ>/.var/app/org.prismlauncher.PrismLauncher/data/PrismLauncher/instances/1.20.1/.minecraft_
2. Создать символьный ссылки на папки:
  *  _config_: `ln -s <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>\config <ПУТЬ К ПАПКЕ MINECRAFT>\.minecraft `
  *  _mods_: `ln -s <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>\mods <ПУТЬ К ПАПКЕ MINECRAFT>\.minecraft`

**ВАЖНО!** Если ваш репозиторий находится не внутри контейнера вам необходимо выдать разрешение на использование папки вручную!!!

***

**Подробнее о наполнении вы можете прочитать на странице [Моды](https://github.com/ponfertato/Minecraft-Stuff/wiki/Mods)**