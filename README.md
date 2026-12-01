# NyerkMeter for Windows

A DPS meter overlay for Aion 2 (Global), built on RATmeter's engine. It works only from the game's
network traffic: it doesn't change the game or read its memory. Whether the game's terms allow a
third-party meter is your call; use it at your own risk.

**[Download the latest version](https://github.com/sidalay/NyerkMeter-Windows-releases/releases/latest)**:
`NyerkMeter-win-x64.zip` under Assets.

These are test builds. The zip's `README.txt` has everything below plus the hotkeys, the other
windows and the settings.

## First time

1. Install [Npcap](https://npcap.com) with its default options (it isn't included). Leave
   "Restrict Npcap driver's access to Administrators only" off, so the meter runs without admin rights.
2. Unzip the folder anywhere you like (keep the `engine` folder next to `NyerkMeter.exe`) and run
   `NyerkMeter.exe`. The build isn't signed, so Windows may say "Windows protected your PC": choose
   **More info**, then **Run anyway**.
3. Start the meter before you log in to the game, so it sees your character's name. Otherwise
   change zone or teleport once.
4. Play in borderless or windowed mode: no overlay can show over exclusive fullscreen.

### Already have Npcap (from NotMeter, RATmeter or Wireshark)?

Skip step 1, but check that Npcap isn't limited to administrators, or the meter never gets past
"Looking for Aion 2 traffic". In PowerShell:

```powershell
Get-ItemPropertyValue HKLM:\SYSTEM\CurrentControlSet\Services\npcap\Parameters -Name AdminOnly
```

- `0`: fine.
- `1`: limited. Run the Npcap installer again with "Restrict Npcap driver's access to Administrators
  only" unticked (your other meter keeps working), or run `NyerkMeter.exe` as administrator.

## Updating

Quit the meter (right-click > Quit NyerkMeter), download the new zip, and unzip it over the old
folder (or into a new one). Settings and boss history are kept in `%APPDATA%\NyerkMeter`.

## Reporting a problem

Say what you did and what happened, plus your Windows version (10 or 11), how many monitors and
each one's scaling, your keyboard layout, and `app.log` from `%LOCALAPPDATA%\NyerkMeter\Logs`.
`engine.log` there can help too, but it may hold other players' names: look through it before you
send it.

## Removing it

Untick Start with Windows, quit (right-click > Quit NyerkMeter), then delete the folder,
`%APPDATA%\NyerkMeter` and `%LOCALAPPDATA%\NyerkMeter`. Npcap has its own uninstaller.

## Licence

NyerkMeter's engine is built on [RATmeter](https://github.com/Kuroukihime/AIon2-Dps-Meter), which is
GPL-3.0; the licence is in the zip as `LICENSE-RATmeter-GPL-3.0.txt`. The source of these builds is
available on request from the author.
