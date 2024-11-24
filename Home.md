<img width="950" src="https://github.com/user-attachments/assets/62cdfaf2-b0c6-4033-b0c9-dfcff567bf11">

<br /><br />

**FLSUN-OS** is an Open Source Operating System for **FLSUN S1** that uses the microSD port of the core board to boot on a new OS.

Which means that the Stock OS is not modified. It’s a kind of dual boot, a simple removal of the microSD card allows to boot on the Stock OS.

This new OS is based on ***Debian 12 Bookworm*** and is ready to use.

Benchmark comparison between **STOCK OS** (Board flsun) and **FLSUN-OS**: [Geekbench.com](https://browser.geekbench.com/v5/cpu/compare/22823940?baseline=22823878)

**What's included:**

  - Moonraker (latest build without modification)<br />
  - Klipper (latest build with modifications for S1 support<b>*</b>)<br />
  - KlipperScreen (latest build with modifications for S1 support)<br />
  - Mainsail (latest build without modification)<br />
  - MJPG-Streamer (latest build)<br />
  - Kiauh (latest build)<br />
  - Moonraker Timelapse support<br />
  - Preconfigured Web interfaces<br />
  - Improved configuration files (M600 support, Drying Box from Web UI support, etc...)<br />
  - Hostname based on MAC address<br />
  - Automatic resizing of available storage space<br />
  - BigTreeTech MMB Cubic support (Chamber Temperature Sensor and Neopixels)<br />
  - Enhanced Delta Calibration support (More accurate and with denser coverage that allows better detection of variations of the bed or in the mechanics of the printer, which can improve print quality)<br />
  - Bed Mesh Type before printing support (Full Bed Mesh, Adaptive Bed Mesh or No Mesh)<br />
  - Easy Installer to facilitate installations and some actions with the simple **`flsun-installer`** command in SSH:<br />
    - Install/Update/Remove Spoolman (Filament Spools Management)
    - Install/Remove GuppyFLO (Remote Access via TCP Proxy)
    - Backup/Restore Klipper configuration files
    - Backup/Restore Moonraker database
    - Delete cache and logs files
    - Update Debian packages
    - Restore Web-UI default settings
    - Restore SSH access for Stock OS

_<b>*</b> All AI features have been removed as they do not work as expected. Only Power Loss Recovery, FLSUN Input Shaper and XY Dimension Calibration features have been kept._

<img width="700" src="https://github.com/user-attachments/assets/572d4bc8-7718-477d-849a-9b9db14c7e63">
