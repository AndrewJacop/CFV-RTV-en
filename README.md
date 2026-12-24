# Cardfight!! Vanguard: Ride to Victory!! — English patch

Unofficial fan translation for the Japanese 3DS game (`CTR-P-AVGJ`, title ID `00040000000AC700`).
Works on **Azahar/Citra** and **real 3DS (Luma3DS)**, with `.3ds` or `.cia` dumps.

## Screenshots

![Screenshot 1](docs/img/01.png)
![Screenshot 2](docs/img/02.png)
![Screenshot 3](docs/img/03.png)
![Screenshot 4](docs/img/04.png)
![Screenshot 5](docs/img/05.png)
![Screenshot 6](docs/img/06.png)
![Screenshot 7](docs/img/07.png)

## Download
Get the latest `RTV-EN-v**.zip` from the [Releases](../../releases) page.

## Use
1. You need your own **decrypted** dump of the Japanese game (GodMode9 → NCSD/CIA image options → Decrypt file).
2. Put `RTV-EN-Patcher.exe` and the game file in one folder (or drag the game onto the exe) and run it.
   Other OS: `python3 RTV-EN-Patcher.py <game file>` (Python 3.8+, nothing to install).
3. It creates a `00040000000AC700` folder:
   - **Azahar/Citra:** right-click game → *Open Mods Location*, copy the folder's contents in.
   - **3DS:** enable *Game patching* in the Luma menu (hold SELECT at boot), copy the folder to `sd:/luma/titles/`.

The patcher contains only differences, no game data, and never modifies your game file.
Home-menu banner/icon stay Japanese.

## Credits

Special thanks to all of those who were the main reason i could do this

| Tool | Used for | Source |
|---|---|---|
| Stride to Victory fan translation (FrogChopi) | Research, approach, RTZ/CTPK format notes (Apache-2.0) | https://github.com/FrogChopi/CF-VANGUARD-STRIDE-TO-VICTORY-FANMADE-TRAD |
| 3dstool | Extracting/rebuilding NCCH, ExeFS, RomFS | https://github.com/dnasdw/3dstool |
| ctrtool, makerom | Inspecting and building 3DS containers | https://github.com/3DSGuy/Project_CTR |
| Kuriimu2 | Texture format reference | https://github.com/FanTranslatorsInternational/Kuriimu2 |
| IDA + 3ds_ida | Code and string-table analysis | https://hex-rays.com/ida-pro , https://github.com/kynex7510/3ds_ida |
| Batch CIA 3DS Decryptor Redux | Decrypting dumps | https://github.com/xxmichibxx/Batch-CIA-3DS-Decryptor-Redux |
| 3dsconv | Converting CIA/3DS dumps | https://github.com/ihaveamac/3dsconv |
| GodMode9 | Dumping/decrypting on console | https://github.com/d0k3/GodMode9 |
| Azahar | Emulator testing | https://github.com/azahar-emu/azahar |
| Luma3DS | LayeredFS on real 3DS | https://github.com/LumaTeam/Luma3DS |

 
