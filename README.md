# Hello Sensus

Apps for SPAppstore, the app installer for the head unit.

## Add this repository

In SPAppstore, open **Repositories**, press **Add repository** and type `mazzarin/sensus-apps`.

## Mjolnir for IHU 3.0

Mjolnir shows CarPlay in full view. The picture is 748 x 856 pixels. The CarPlay view of your car is only 748 x 480 pixels.
The hardware of your car decodes the picture. FM continues to play.

> [!CAUTION]
> Unofficial software can cause permanent damage to the head unit. You use Mjolnir at your own risk.
> You are responsible for safe driving. Obey the laws of your country.

Mjolnir is a beta. Version 0.1.23 operated correctly in one car. We did not test version 0.1.26 in a car.

### Open CarPlay

1. Open Mjolnir.
2. Connect your iPhone. CarPlay opens in full view automatically.
3. To close CarPlay, push the home button of your car.

You can also connect your iPhone before you open Mjolnir. Your car then connects it again automatically. This can take 30 seconds.

If CarPlay does not open, disconnect your iPhone. Then connect it again.

### High resolution

With High resolution, your iPhone sends a picture of 940 x 1080 pixels. The head unit makes this picture smaller for the screen.

Version 0.1.26 also tells your iPhone that the screen is larger. The buttons and the text must then become smaller, with more space for
the map and the widgets. We did not test this change in a car.

1. Open Mjolnir on the home screen. Do not open full view.
2. Tap **High resolution**.
3. Tap **Open full view**.

To go back, do these steps again.

### Odinforce

Odinforce makes the movement smoother when you scroll. In the test car, the screen showed approximately 55 pictures each second.
Without Odinforce, it showed approximately 30.

Odinforce is on at the first start. While it is on, the button shows gold lightning.

If the picture is not correct, set Odinforce to off:

1. Open Mjolnir on the home screen. Do not open full view.
2. Tap **Odinforce**.
3. Tap **Open full view**.

### Changes

| Version | Change |
|---|---|
| 0.1.26 | High resolution gives more space to CarPlay. If your iPhone was connected during the update, disconnect it. Then connect it again. |
| 0.1.25 | The Odinforce button shows gold lightning. |
| 0.1.24 | Odinforce is on at the first start. Mjolnir stays open when your iPhone does not open CarPlay immediately. |
| 0.1.23 | Odinforce is a new function. |

The file `PORT-IHU30.md` in the source tells you which functions operated in the car.

## Stormbreaker for IHU 3.0 (test app)

In the list of apps of your car, the name is **Storm Breaker**. It has five tests:

- **The map test:** the app shows the **map from your iPhone** on the driver display, between the gauges, until you stop the test. Then the map of your car comes back.
  With version 0.1.8 in one car, the map was visible for 64 seconds, with 14 to 15 pictures each second. The app asks for 15.
  New in version 0.1.9: while the map is visible, the page of Stormbreaker has buttons for the scale, the view, the arrival time and the compass. In version 0.1.8, the buttons above CarPlay were not visible in the car. There is also a larger map. From light to dark, the map changes softly.
- **The resize test:** can CarPlay become small, and then large again, while your iPhone stays connected? With version 0.1.5 in one car, CarPlay became small and large two times.
  A complete picture came after 0.2 to 0.5 seconds.
- **The size button:** in some cars, CarPlay has a button with two arrows that makes it smaller or larger. Can your iPhone show this button in your car, too? With version 0.1.7 in one car, the button was there and changed the size five times out of five.
  Below the small CarPlay, the app shows its own text and buttons.
- **The test picture:** the app shows its own picture between the gauges for 10 seconds. In one car, this picture was visible.
- **The video test:** can the video decoder of your head unit decode two videos at the same time? With version 0.1.5 in one car, the decoder decoded each video correctly.
  But its memory was not sufficient for two separate videos. Version 0.1.8 put the pictures of the two videos into one video, in turns. In one car, all 80 pictures were correct. The map does not use this method yet. The test does not use your iPhone.

All other functions come from Mjolnir 0.1.15.

**Use it only while the car is parked, and at your own risk.** The new parts of version 0.1.9 did not run in a car yet. Their results come from tests on a computer.
The app writes two values into the display chip (map and test picture). It writes into the memory of the CarPlay program of your car (map test, resize test and size button). The video test uses the video decoder of your car. The app does not change the files of
your car. A restart of the head unit removes all changes.

If a problem occurs, close the app. Then disconnect your iPhone and restart your head unit.

The log does not contain pictures of a map. But it contains times and technical data of your car.

### Before you start

1. Park the car.
2. Restart your head unit, if Mjolnir or a different version of Stormbreaker was open.
3. Open Stormbreaker. The full view opens automatically. If it does not open, tap **Open full view**.

Only one of the apps Stormbreaker and Mjolnir can operate at a time.

### Test 1: the map from your iPhone

1. Make the map of your car visible between the gauges.
2. Tap **Map from your iPhone**. If you want a larger map, tap **Large map: off** first. Then the text is **Large map: on**.
3. Disconnect your iPhone, if it is connected. Then connect it. CarPlay opens automatically.
4. Open Apple Maps in CarPlay. Start a route, if possible.
5. Look between the gauges. Move the map or change the route.
6. If the map between the gauges shows the full route, change the view of Apple Maps on the center screen. Look if the two views change places. This is known from an Audi, but not from this car.
7. Push the button for the home screen. Then open the full view again. The page has the buttons for the map. Tap each one, and look between the gauges after each tap.
8. If your car can remove its map from the driver display, do this for 10 seconds. Then show it again. The map from your iPhone must come back.
9. Tap **Stop the map test** on the same page.
10. Look between the gauges again. The map of your car must be there.
11. Tap **Yes** or **No**.

If the head unit is much too slow for the map, the map of your car comes back for some seconds. Then the map from your iPhone is there again.
If you change **Large map**, your iPhone must connect again. The app tells you this.

### Test 2: the resize test

1. Tap **Resize test**.
2. Disconnect your iPhone, if it is connected. Then connect it. CarPlay opens automatically.
3. Open a list, for example in Music. Move the list up and down slowly for one minute. If nothing moves, your iPhone sends no pictures, and the test has no result.
   Look at CarPlay. It must become small, large, small and large again.
4. When the question comes, tap **Yes** or **No**.

### Test 3: the size button

1. Tap **Size button**.
2. Disconnect your iPhone, if it is connected. Then connect it. CarPlay opens automatically.
3. Find a button with two arrows in CarPlay. Look in the CarPlay dashboard, in Maps and in Music.
4. If you find it, tap it. CarPlay must become small. Tap it again. CarPlay must become large.
5. If you do not find it, tap **Small size** at the top. This is a button of Stormbreaker. Then look for the button with two arrows again. To make CarPlay large, tap **Full size**.
6. Tap **Stop test**. When the question comes, tap **Yes** or **No**.

### Test 4: the test picture

1. Tap **Show the test picture**. Look between the gauges.
2. Wait until the map of your car comes back. Then tap **Yes** or **No**.

### Test 5: the video test

1. Do this test before the tests with your iPhone, or close Stormbreaker and open it again. Disconnect your iPhone.
2. Tap **Start the video test**. Wait approximately 20 seconds. Do not connect your iPhone during the test.
3. Read the result on the screen.
4. Engage reverse gear and make sure that the picture of the reversing camera comes. **Do this before you drive.** If the picture does not come, restart your head unit.

The log is in `\HDD3\homebrew\logs\Stormbreaker`. The `README.md` in the source tells you what each result means.

The decoder for the map is from [FFmpeg](https://ffmpeg.org) (LGPL 2.1). The method for the map comes from [Sensus-CarPlay-Core](https://github.com/nis057489/Sensus-CarPlay-Core).
[Android Auto+](https://github.com/aaayd/SensusAndroidAutoPlus) showed first that a live map operates between the gauges of an IHU 3.0.

Every version is in `packages/`, and its buildable source with the licenses in `sources/`.

## For the maintainer

`repo-tool.py` is in the `tools` folder of SPAppstore; `docs/repositories.md` there explains it.

    python repo-tool.py add    . path/to/app-folder --version 1.0.0 --summary "What it does"
    python repo-tool.py check  .
    python repo-tool.py test   .        # installs every app with the real Store service, on a PC
    python repo-tool.py remove . "App name"

Commit `spappstore.json` and `packages/` and push: the Store reads the published files.
