# Hello Sensus

Apps for SPAppstore, the app installer for the head unit.

## Add this repository

In SPAppstore, open **Repositories**, press **Add repository** and type `mazzarin/sensus-apps`.

## Mjolnir for IHU 3.0

CarPlay in full view (748x856 instead of 748x480), decoded by the car's own hardware. FM keeps playing. Install it through the Store.
It is a test build and has run in one car, so try it parked. Up to 0.1.13 its name was Nemoplay: the update takes its place.

- Open it, and CarPlay comes into full view by itself.
- An iPhone that was plugged in first is connected once more by itself. If it stays silent after that, it has to be unplugged and connected
  again. Mjolnir says so.
- After the reversing camera CarPlay comes back by itself.

New in 0.1.14, not seen in a car yet: a new name and icon, and only CarPlay: the browser, the news and the game are gone. The iPhone is asked for up to
60 pictures a second, and the app hands them to the display on a thread of its own. If that does no good or fails, it goes back to 30 by itself.

What was seen in the car and what was not is in `PORT-IHU30.md` in the source.

## Stormbreaker for IHU 3.0 (test app)

Stormbreaker gives the answer to one question: can CarPlay become small, and then large again, while the iPhone stays connected? All other
functions come from Mjolnir 0.1.14, the next version of Nemoplay.

**Use it only while the car is parked, and at your own risk.** It has not run in a car yet. All results come from tests on a computer. The app
writes into the memory of the car's CarPlay program. It does not change the files of the car, and a restart of the head unit removes all changes.

1. Park the car.
2. Disconnect the iPhone.
3. Restart the head unit.
4. Make sure that Nemoplay and Mjolnir are closed. Only one of these apps can operate at a time.
5. Open Stormbreaker.
6. Tap **Open full view**.
7. Tap **Start the resize test**.
8. Connect the iPhone. CarPlay opens in full view.
9. Tap **Small size**. All of CarPlay must be in the top part of the screen, and the bottom part must be empty.
10. Tap **Yes** or **No**. The app writes your answer to the log.
11. Tap **Full size**. CarPlay must fill the full view again.
12. Tap **Stop test**, or close the app.

If a problem occurs, close the app. Then disconnect the iPhone and restart the head unit.

The log is in `\HDD3\homebrew\logs\Stormbreaker`. The `README.md` in the source tells you what each result means.

Every version is in `packages/`, and its buildable source with the licenses in `sources/`.

## For the maintainer

`repo-tool.py` is in the `tools` folder of SPAppstore; `docs/repositories.md` there explains it.

    python repo-tool.py add    . path/to/app-folder --version 1.0.0 --summary "What it does"
    python repo-tool.py check  .
    python repo-tool.py test   .        # installs every app with the real Store service, on a PC
    python repo-tool.py remove . "App name"

Commit `spappstore.json` and `packages/` and push: the Store reads the published files.
