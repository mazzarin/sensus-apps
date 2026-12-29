# Hello Sensus

Apps for SPAppstore, the app installer for the head unit.

## Add this repository

In SPAppstore, open **Repositories**, press **Add repository** and type `mazzarin/sensus-apps`.

## Mjolnir for IHU 3.0

Mjolnir shows CarPlay in full view (748x856 pixels). The CarPlay view of your car is only 748x480 pixels. The hardware of your car decodes the picture. FM continues to play.

**This is a test build. Use it only while your car is parked, and at your own risk.** Version 0.1.23 showed CarPlay in full view in one car. Version 0.1.25
has not run in a car yet.

The name of versions 0.1.13 and earlier is Nemoplay. When you install the update, Mjolnir replaces Nemoplay.

1. Park your car.
2. Open Mjolnir.
3. Connect your iPhone. CarPlay opens in full view automatically.

You can also connect your iPhone first. Your car then tries to connect it again automatically. If your iPhone does not send a picture, disconnect it. Then connect it again.
After the rear camera, CarPlay comes back automatically.

New in 0.1.25:

- **Odinforce** is the new name of Optimization. The function is the same. Gold lightning moves around the button while it is on.

New in 0.1.24:

- **Optimization** is the new name of Direct drawing, and it is on at first. In the test car, the screen showed approximately 55 pictures each second while we scrolled. With the standard method, it showed approximately 30. **High resolution** was equally fast.
  If you see a picture that is not correct, park your car and tap **Optimization** to turn it off.
- Sometimes the CarPlay view of your car opened and closed Mjolnir, immediately after you connected your iPhone. We saw this one time. This version has a correction for it.

New in 0.1.23:

- **Direct drawing** is a new switch in Mjolnir. It is off at first. With it, Mjolnir puts the pictures directly into the memory of the display. In the test car, the usual method shows approximately 30 pictures each second
  while you scroll. The new method can possibly show more, and the movement is then smoother.
  To use it, park your car, tap the switch and open full view. You do not have to connect your iPhone again.
- Each time that CarPlay opens, Mjolnir compares a picture from the two methods. You do not see this. If they are not the same, or if the new method fails, Mjolnir goes back to the usual method and shows a message.
- The smoothness test is complete, and it is not in the app now.

New in 0.1.22:

- While you scroll, Mjolnir shows each second picture. In the test car, the movement was approximately two to three times as even with this method. The number of pictures that you see each second is the same as before, approximately 30.

New in 0.1.21:

- If you connected your iPhone before you opened Mjolnir, the CarPlay view of your car could open and close Mjolnir. We saw this one time, with a different iPhone. This version has a correction for it.
- **High resolution** operated correctly in the test car with a maximum of 60 pictures each second. Thus, the special test for this is not in the app now.
- The log now also contains the size of each picture for the roughest and the smoothest seconds. It contains no pictures and no texts from your iPhone.

New in 0.1.20:

- Mjolnir asks your iPhone for a maximum of 60 pictures each second again. Version 0.1.19 asked for 30, and in the test car this made the movement less smooth while you scroll.
- **High resolution** also asks for 60 now. If the decoder of your car cannot do this, Mjolnir goes back to 30.
- Your iPhone gets this number only when you connect it. After you install this version, disconnect your iPhone one time. Then connect it again.
- While you scroll, Mjolnir records the times of each picture for the log. This helps us to find why the movement is not always smooth. The log contains no pictures and no texts from your iPhone.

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
