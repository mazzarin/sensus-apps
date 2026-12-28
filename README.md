# Hello Sensus

Apps for SPAppstore, the app installer for the head unit.

## Add this repository

In SPAppstore, open **Repositories**, press **Add repository** and type `mazzarin/sensus-apps`.

## Mjolnir for IHU 3.0

Mjolnir shows CarPlay in full view (748x856 pixels). The CarPlay view of your car is only 748x480 pixels. The hardware of your car decodes the picture. FM continues to play.

**This is a test build. Use it only while your car is parked, and at your own risk.** Version 0.1.18 showed CarPlay in full view in one car. Version 0.1.19
has not run in a car yet.

The name of versions 0.1.13 and earlier is Nemoplay. When you install the update, Mjolnir replaces Nemoplay.

1. Park your car.
2. Open Mjolnir.
3. Connect your iPhone. CarPlay opens in full view automatically.

You can also connect your iPhone first. Your car then tries to connect it again automatically. If your iPhone does not send a picture, disconnect it. Then connect it again.
After the rear camera, CarPlay comes back automatically.

New in 0.1.19:

- Mjolnir asks your iPhone for a maximum of 30 pictures each second, and not 60. The display of the test car shows 30, and 30 pictures fit into this at regular intervals. We do not know yet if scrolling is smoother in a car.
- Your iPhone gets this number only when you connect it. After you install this version, disconnect your iPhone one time. Then connect it again.

New in 0.1.18:

- Earlier versions went back to the old method to draw the pictures if the display did not show more than 30 pictures each second. Mjolnir does not do this now, and it corrects this change if an earlier version made it.
- If your iPhone already has the full size from Mjolnir or Stormbreaker, CarPlay opens immediately. Your car does not connect your iPhone again.
- After you change **High resolution**, your car tries one time to connect your iPhone again. If this is not successful, Mjolnir asks you to disconnect your iPhone from then on. In the test car, it was not successful.
- The texts in the app are shorter, and the app has a new icon.

New in 0.1.17:

- Mjolnir did a test while you scroll: it waited for 0 to 10 milliseconds before a picture. In the test car, this did not help. Thus, 0.1.18 does not contain this test.
- When your car connects your iPhone again, it waits for 3.5 seconds first.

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

Stormbreaker gives the answers to three questions:

- **The test picture:** can an app show a picture on the driver display, between the gauges? The app shows its own picture for 10 seconds. Then the map of your car comes back.
- **The map test:** does your iPhone send its map for the driver display? The app counts the pictures and writes data to the log. **It does not show the map of your iPhone.**
- **The resize test:** can CarPlay become small, and then large again, while your iPhone stays connected?

All other functions come from Mjolnir 0.1.15.

**Use it only while the car is parked, and at your own risk.** The three tests have not run in a car yet. Their results come from tests on a computer. The app writes two values into the
display chip (test picture), and it writes into the memory of the CarPlay program of your car (the other two tests). It does not change the files of your car. A restart of the head
unit removes all changes.

If a problem occurs, close the app. Then disconnect your iPhone and restart your head unit.

**The log can show your position.** It contains a small picture of the map of your car and one picture of the map of your iPhone. Do not give the log to other persons.

### Before you start

1. Park the car.
2. Make sure that Nemoplay and Mjolnir are closed. Only one of these apps can operate at a time.
3. Open Stormbreaker. The full view opens automatically. If it does not open, tap **Open full view**.

The buttons for the tests are always available, also when your iPhone is connected. To go back to them from CarPlay, push the button for the home screen. Then open the full view again.

### Test 1: the test picture

1. Make the map of your car visible between the gauges.
2. Tap **Show the test picture**.
3. Look between the gauges. The picture shows an axe, the word STORMBREAKER and four colored frames. Make a photo, if possible.
4. Wait until the map of your car comes back.
5. Tap **Yes** or **No**. If you tap **No**, the app tries a second method. Look between the gauges again.

### Test 2: the map test

1. Tap **Start the map test**.
2. Disconnect your iPhone, if it is connected. Then connect it. CarPlay opens automatically.
3. Open Apple Maps in CarPlay. Start a route, if possible.
4. Look at the counter at the top right. The test stops 30 seconds after the first picture.

### Test 3: the resize test

1. Tap **Start the resize test**.
2. Disconnect your iPhone, if it is connected. Then connect it. CarPlay opens automatically.
3. Tap **Small size**. All of CarPlay must be in the top part of the screen, and the bottom part must be empty.
4. Tap **Yes** or **No**. The app writes your answer to the log.
5. Tap **Full size**. CarPlay must fill the full view again.
6. Tap **Stop test**, or close the app.

The log is in `\HDD3\homebrew\logs\Stormbreaker`. The `README.md` in the source tells you what each result means.

Every version is in `packages/`, and its buildable source with the licenses in `sources/`.

## For the maintainer

`repo-tool.py` is in the `tools` folder of SPAppstore; `docs/repositories.md` there explains it.

    python repo-tool.py add    . path/to/app-folder --version 1.0.0 --summary "What it does"
    python repo-tool.py check  .
    python repo-tool.py test   .        # installs every app with the real Store service, on a PC
    python repo-tool.py remove . "App name"

Commit `spappstore.json` and `packages/` and push: the Store reads the published files.
