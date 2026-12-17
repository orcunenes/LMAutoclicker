# LMAutoclicker

Two small Python autoclickers I made for personal use. They look for an image on the screen and click, so a game can run in an emulator while you are away.

| Folder | What it does |
|---|---|
| [`lords-mobile`](lords-mobile) | Claims quests in Lords Mobile. I had more than 6,000 waiting. |
| [`loa`](loa) | Keeps clicking the Luck chest until the item you want appears, then stops. |

## Run it

You need Windows and Python 3.

```bash
pip install -r requirements.txt
```

1. Open the game in your emulator.
2. Double-click `start.bat` in the folder you want.
3. Press <kbd>K</kbd> to start or pause.

To quit, close the console window.

## If it doesn't find the button

The `image*.PNG` files are screenshots of the buttons. If your emulator uses another resolution, replace them with your own screenshots, keeping the same names.

Many games forbid automation, so check the rules before using this on an account you care about.
