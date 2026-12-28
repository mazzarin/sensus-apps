# Hello Sensus

Apps for SPAppstore, the app installer for the head unit.

## Add this repository

In SPAppstore, open **Repositories**, press **Add repository** and type `mazzarin/sensus-apps`.

## Nemoplay for IHU 3.0

CarPlay in full view (748x856 instead of 748x480), decoded by the car's own hardware. FM keeps playing. Install it through the Store.
It is a test build and has run in one car, so try it parked.

- Open it, and CarPlay comes into full view by itself.
- An iPhone that was plugged in first is connected once more by itself. If CarPlay has already been on the screen since the car was
  started, it may have to be unplugged and connected again. Nemoplay says so.
- After the reversing camera CarPlay comes back by itself.

New in 0.1.12, not seen in a car yet: the display is asked for 60 pictures a second too, and the iPhone is connected once more sooner.

What was seen in the car and what was not is in `PORT-IHU30.md` in the source.

Every version is in `packages/`, and its buildable source with the licenses in `sources/`.

## For the maintainer

`repo-tool.py` is in the `tools` folder of SPAppstore; `docs/repositories.md` there explains it.

    python repo-tool.py add    . path/to/app-folder --version 1.0.0 --summary "What it does"
    python repo-tool.py check  .
    python repo-tool.py test   .        # installs every app with the real Store service, on a PC
    python repo-tool.py remove . "App name"

Commit `spappstore.json` and `packages/` and push: the Store reads the published files.
