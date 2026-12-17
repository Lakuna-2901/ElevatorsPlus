![Logo](https://cdn.discordapp.com/attachments/694871086071939102/705877308229156884/ElevatorS.png)
The realistic elevators plugin for Minecraft servers hosted on Spigot 1.13 - 1.15.

## Installation
1) Firstly, please, check if your server version compatible with required version for this plugin
2) Download plugin JAR from the [releases page](https://github.com/SoKnight/ElevatorsPlus/releases) or 
compile it from sources by instruction below
3) Also you must install required [SKLibrary](https://github.com/SoKnight/SKLibrary) to use this plugin
4) Put downloaded or compiled JAR with `SKLibrary` together into your `plugins` folder
5) Restart your server!

## Compiling from sources
See instruction for compiling plugin JAR from sources below. Instruction presented for Linux systems, 
but compiling process for Windows is similar.

### Requirements
You must have installed `Maven 3` and `JDK 8` (or above, but it isn't been tested).

### Compiling
1) Download sources using `git clone https://github.com/SoKnight/ElevatorsPlus.git eplus`
2) Go to repository output folder using `cd eplus`
3) Compile JAR from sources using `mvn install`
4) Go to maven output folder using `cd target`
5) See the compiled `ElevatorsPlus.jar` :)


## Paper 1.21.1 port (2.1.1-lakuna.1)

Unofficial revival port by Lakuna (fork of SoKnight/ElevatorsPlus 2.1.1,
GPL-3.0; see LICENSE, also bundled in the jar).

- Paper API 1.21.1 / Java 21, `api-version: '1.21'`
- SKLibrary 1.7.0 (same author, GPL-3.0, tag `1.7.0`) is built against
  Paper 1.21.1 and shaded into the jar together with ORMLite/JSoup and
  commons-lang 2.6 (relocated), so no separate SKLibrary plugin is needed.
  To rebuild, first `mvn install` SKLibrary 1.7.0 locally (paper-api
  1.21.1, Java 21, Lombok 1.18.34), then `mvn package` here.
- `ItemFlag.HIDE_POTION_EFFECTS` -> `HIDE_ADDITIONAL_TOOLTIP`,
  `Enchantment.ARROW_DAMAGE` -> `Enchantment.POWER`
- Database: fixed reversed SQLite/MySQL connection-source arguments
  (MySQL credentials were never passed) and updated driver class names
  (`com.mysql.cj.jdbc.Driver`).
- Verified on Paper 1.21.1: clean enable, SQLite database creation,
  `/eplus help` and `/eplus list` via console and a bot player.
  Creating/riding an actual elevator was not verified.
