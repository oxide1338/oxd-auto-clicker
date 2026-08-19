# OXD Auto Clicker

Minimal Tkinter auto-clicker for Windows with global hotkeys, dark and light themes, and EN/RU/UK localization.

## Run

```powershell
py -m pip install -r requirements.txt
py main.py
```

## Notes

- The 100,000 CPS value is an input limit, not a guaranteed physical click rate. Windows, `pynput`, browsers and CPS-test sites limit or coalesce very rapid mouse events.
- Clicking the `IDLE` status unlocks the easter egg, raises the configurable limit to 200,000 CPS, and makes the snowflake setting available.
- User settings are stored in `~/.oxdac/settings.json`.
