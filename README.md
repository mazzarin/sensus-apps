# Hello Sensus

Apps for SPAppstore, the app installer for the head unit.

## Add this repository

In SPAppstore, open **Repositories**, press **Add repository** and type `mazzarin/sensus-apps`.

## Mjolnir for IHU 3.0

Mjolnir shows CarPlay in full view (748x856 pixels). The CarPlay view of your car is only 748x480 pixels. The hardware of your car decodes the picture. FM continues to play.

**This is a test build. Use it only while your car is parked, and at your own risk.** Version 0.1.16 showed CarPlay in full view in one car. Version 0.1.17
has not run in a car yet.

The name of versions 0.1.13 and earlier is Nemoplay. When you install the update, Mjolnir replaces Nemoplay.

1. Park your car.
2. Open Mjolnir.
3. Connect your iPhone. CarPlay opens in full view automatically.

You can also connect your iPhone first. In most cases, your car then connects it again automatically. If your iPhone does not send a picture, disconnect it. Then connect it again.
After the rear camera, CarPlay comes back automatically.

New in 0.1.17:

- Mjolnir does a test while you scroll: it waits for 0 to 10 milliseconds before a picture, and it uses the time that shows the most pictures. The test is complete after approximately 10 to 15 seconds of scrolling.
  We do not know yet if this helps in a car.
- When your car connects your iPhone again, it waits for 3.5 seconds first. In the test car, 3.3 seconds were too short.

New in 0.1.16:

- High resolution: your iPhone can send a picture of 940x1080 pixels. The head unit makes it smaller for the screen. Text can look sharper. This function operated in the test car. It is off until you tap **High resolution**
  in Mjolnir. If it does not operate correctly, Mjolnir goes back to the standard resolution. Thank you to kaamo5 for this size and for the method that keeps touches correct.
- Mjolnir draws its own window less frequently. In the test car, this did not change the number of pictures that the display shows.
- When your car connects your iPhone again, it waits for 3.3 seconds first.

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

Stormbreaker gives the answers to two questions:

- **The resize test:** can CarPlay become small, and then large again, while your iPhone stays connected?
- **The display check:** how does your car show its map on the driver display, between the gauges? The check only reads data. **It does not show the map of your iPhone on the
  driver display.** The data is necessary before an app can possibly do this.

All other functions come from Mjolnir 0.1.15.

**Use it only while the car is parked, and at your own risk.** It has not run in a car yet. All results come from tests on a computer. For the resize test, the app writes into
the memory of the CarPlay program of your car. It does not change the files of your car, and a restart of the head unit removes all changes.

Do the first run of Mjolnir 0.1.15 in your car before you use Stormbreaker. The two apps use the same new thread for the pictures. Only one of these apps can operate at a time.

If a problem occurs, close the app. Then disconnect your iPhone and restart your head unit.

### The resize test

1. Park the car.
2. Disconnect your iPhone.
3. Restart your head unit.
4. Make sure that Nemoplay and Mjolnir are closed.
5. Open Stormbreaker.
6. Tap **Open full view**.
7. Tap **Start the resize test**.
8. Connect your iPhone. CarPlay opens in full view.
9. Tap **Small size**. All of CarPlay must be in the top part of the screen, and the bottom part must be empty.
10. Tap **Yes** or **No**. The app writes your answer to the log.
11. Tap **Full size**. CarPlay must fill the full view again.
12. Tap **Stop test**, or close the app.

### The display check

1. Park the car.
2. Disconnect your iPhone.
3. Make the map of your car visible between the gauges.
4. Open Stormbreaker.
5. Tap **Open full view**.
6. Tap **Check the driver display**. The result shows after some seconds.
7. Set the map between the gauges to off. Do not close Stormbreaker.
8. Wait 15 seconds.
9. Set the map to on again.
10. Wait 15 seconds.
11. Go back to the full view of Stormbreaker.
12. Tap **Stop the display check**. If you do not tap it, the check stops automatically after 3 minutes.

Steps 7 to 10 are important: they can show which picture is the map. Write down the time of steps 7 and 9. If you cannot set the map to off in your car, ignore these steps.

The log is in `\HDD3\homebrew\logs\Stormbreaker`. The log of the display check does not contain your map or your position. The `README.md` in the source tells you what each
result means.

Every version is in `packages/`, and its buildable source with the licenses in `sources/`.

## For the maintainer

`repo-tool.py` is in the `tools` folder of SPAppstore; `docs/repositories.md` there explains it.

    python repo-tool.py add    . path/to/app-folder --version 1.0.0 --summary "What it does"
    python repo-tool.py check  .
    python repo-tool.py test   .        # installs every app with the real Store service, on a PC
    python repo-tool.py remove . "App name"

Commit `spappstore.json` and `packages/` and push: the Store reads the published files.
