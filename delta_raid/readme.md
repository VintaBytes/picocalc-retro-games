# DELTA RAID v0.6

**A retro-style vertical scrolling shooter for the PicoCalc, inspired by classic arcade games and River Raid.**

Take control of an aircraft and navigate a winding river through ten increasingly challenging sectors. Avoid the riverbanks, dodge enemy aircraft, helicopters and patrol boats, destroy hostile vehicles, and refuel along the way to keep your mission alive.

Complete the campaign to unlock an endless, procedurally generated river where your flying skills and fuel management determine how far you can go.

<p align="center">
  <img src="img/delta_raid_01.png" alt="" width="320">
  <img src="img/delta_raid_02.png" alt="" width="320">
</p>
<p align="center">
  <img src="img/delta_raid_04.png" alt="" width="320">
  <img src="img/delta_raid_03.png" alt="" width="320">
</p>

## Features

- Ten handcrafted sectors followed by an endless procedural stage.
- Smooth, hardware-accelerated vertical scrolling.
- Two graphics modes: 320×320 detailed and 160×160 retro.
- Up to 60 FPS on the Raspberry Pi Pico 2 W.
- Original pixel art, music and sound effects.
- Four-voice audio synthesis.
- English and Spanish interfaces.
- Adjustable music and sound volume.
- Persistent settings and top five high scores stored on the SD card.

## Controls

| Key | Action |
|---|---|
| Left / Right | Move the aircraft |
| Up / Down | Accelerate / slow down |
| Z / Space | Fire |
| P | Pause / resume |
| X | Mute / unmute |
| Enter | Start / confirm |
| F1 | Help |
| F2 | High scores from the title screen |
| F5 | Options from the title screen |

## About the project

DELTA RAID is the first complete game developed using **PicoGame SDK**, an experimental C11 game development framework designed for the PicoCalc and Linux.

The game also serves as a real-world test of the SDK's graphics engine, hardware scrolling, sprite rendering, audio synthesis, collision detection, user interface and persistent storage capabilities.

## Download and installation

The current release is distributed as a UF2 firmware file for the **PicoCalc equipped with a Raspberry Pi Pico 2 W (RP2350)**.

Put your Pico into BOOTSEL mode and copy `DELTA-RAID-0.6.uf2` to the mounted USB drive.

**[Download RP2350A UF2 file](https://github.com/VintaBytes/picocalc-retro-games/blob/main/delta_raid/delta-raid-picocalc.uf2)**

## Feedback welcome!

This is an early playable release shared to gather feedback while development of PicoGame SDK continues.

Comments about gameplay, difficulty, controls, graphics, sound, performance and hardware compatibility are particularly welcome.

Have fun, keep an eye on your fuel, and stay away from the riverbanks!

**Developed by Ariel Palazzesi — VintaBytes.**
