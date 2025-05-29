# OrigemZ Extraction - Wiki

![Extractions Opened](https://github.com/SigWars/SIG-Extraction-Wiki/blob/main/joining.png?raw=true)
<br>
![Extractions Opened](https://github.com/SigWars/SIG-Extraction-Wiki/blob/main/lobby.png?raw=true)
<br>
![Extractions Opened](https://github.com/SigWars/SIG-Extraction-Wiki/blob/main/extractions_opened.png?raw=true)

## Overview

**OrigemZ Extraction** is a modular and highly optimized extraction/event system for DayZ servers.  
It is designed to provide dynamic PvPvE events, extractions, and lobby management with maximum performance and flexibility.

---

## Main Features

- **Dynamic Extraction Events:**  
  Create and manage extraction points, lobbies, and event areas anywhere on the map.

- **Flexible Trigger System:**  
  Supports multiple trigger types (`TELEPORT`, `LOBBY`, `EVENT`, `EXTRACTION`) with customizable shapes and behaviors.

- **Automatic Player Management:**  
  Handles player entry, extraction, and event flow automatically, including VIP and admin support.

- **Anti Glitch:**  
  Automatically kills players who try to log in the event area or join the event using fly hack or other cheats.

- **Automatic Map Markers:**  
  Handles map markers automatically (currently supported for Expansion Navigation).

- **Highly Configurable:**  
  All settings, positions, and behaviors are defined in easy-to-edit JSON files.

- **Integrated HUD and Notifications:**  
  Players receive clear feedback and instructions via custom HUD and notification systems.

---

## Performance & Optimization

- **Efficient Trigger Checks:**  
  The mod uses Enum's to optimized spatial checks and event logic to minimize server load, even with many active triggers and players.

- **Smart Teleportation:**  
  Teleportation and extraction logic avoid unnecessary calculations and only run when needed.

- **Minimal Tick Impact:**  
  All heavy operations are distributed or run asynchronously, ensuring smooth gameplay and no server lag.

- **Lightweight Data Handling:**  
  Configuration and runtime data are kept in memory-efficient structures, and all file operations are optimized for speed.

---

## Config files
* [GeneralSetting.json](https://github.com/SigWars/SIG-Extraction-Wiki/wiki/GeneralSetting.json)
* [ExtractionTriggers.json](https://github.com/SigWars/SIG-Extraction-Wiki/wiki/ExtractionTriggers.json)
* [InEventSpawnPoints.json](https://github.com/SigWars/SIG-Extraction-Wiki/wiki/InEventSpawnPoints.json)

## Credits:
#3RNO for sounds and BlackScreen effect class

