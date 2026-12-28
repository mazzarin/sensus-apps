# Hello Sensus

Apps for SPAppstore, the app installer for the head unit.

## Add this repository

In SPAppstore, open **Repositories**, press **Add repository** and type `mazzarin/sensus-apps`.

## Mjolnir for IHU 3.0

Mjolnir shows CarPlay in full view (748x856 pixels). The CarPlay view of your car is only 748x480 pixels. The hardware of your car decodes the picture. FM continues to play.

**This is a test build. Use it only while your car is parked, and at your own risk.** Version 0.1.13 operated correctly in one car. Versions 0.1.14 and 0.1.15
have not run in a car yet.

The name of versions 0.1.13 and earlier is Nemoplay. When you install the update, Mjolnir replaces Nemoplay.

1. Park your car.
2. Open Mjolnir.
3. Connect your iPhone. CarPlay opens in full view automatically.

You can also connect your iPhone first. In most cases, your car then connects it again automatically. If your iPhone does not send a picture, disconnect it. Then connect it again.
After the rear camera, CarPlay comes back automatically.

New in 0.1.15:

- 0.1.15 corrects small faults in the test of the new method to draw the pictures. A failure that has a different cause does not stop the new method now.
- The texts are shorter and easier to understand.

New in 0.1.14:

- The new name is Mjolnir, and the app has a new icon.
- The app contains only CarPlay. The browser, the news and the game are not in the app now.
- Mjolnir asks your iPhone for a maximum of 60 pictures each second. A separate thread draws the pictures. If this causes a failure in the first 20 seconds, or if pictures
  collect in the queue, Mjolnir goes back to 30.

The file `PORT-IHU30.md` in the source tells you which functions we saw in the car.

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
