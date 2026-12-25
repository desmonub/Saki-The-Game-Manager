# Saki, the game manager

A desktop tool for Windows that keeps Valorant and Steam accounts and Valorant crosshairs in one place. It is written in Python with a customtkinter window.

It can:

- add, view, update and delete saved accounts, and type the login into the Valorant or Steam client
- save crosshair codes and import one through Valorant's settings screen
- wait for agent select, then pick and lock the agent you chose

The clicking and typing works by taking screenshots and matching them against the images in `ima/`.

## Setup

```bash
pip install customtkinter opencv-python numpy pyautogui pillow
python Game_Manager.py
```

Run it from the repo folder, because the image and data paths are relative.

## Before you use it

- Passwords are saved as plain text in `pass.txt` and `spass.txt` next to the app, and shown on screen when you view accounts. Don't use it on a shared computer.
- The screenshots date from 2023. If Valorant or Steam have changed their screens since, the automation will sit waiting for a match, and newer agents are not listed.
- Automating a game client can break its terms of service and put your account at risk.

[VayomTyagi](https://github.com/VayomTyagi) contributed to it too.

## Licence

GPL-3.0, see [LICENSE](LICENSE).
