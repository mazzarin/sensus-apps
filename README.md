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

Mjolnir is a beta.

### Open CarPlay

1. Open Mjolnir.
2. Connect your iPhone. CarPlay opens in full view automatically.
3. To go to the home screen, push the home button of your car. This closes CarPlay. To open it again, open Mjolnir.

You can also connect your iPhone before you open Mjolnir. Mjolnir then connects it again automatically. This can take 30 seconds.

If CarPlay does not open, disconnect your iPhone. Then connect it again.

If Mjolnir was open when you stopped your car, CarPlay opens at the next start when your iPhone connects. If CarPlay is not
on the screen after the start, open Mjolnir.

In Apple Maps on iOS 26 or later, you can use two fingers to change the zoom. The closed tile of Mjolnir shows the title and the artist of
your music.

### Settings

It is not necessary to change the settings. To open them, tap the Mjolnir icon in CarPlay. Then tap **Settings**. To go back, tap **Back**
and **Open CarPlay**. Mjolnir keeps your settings for the next start.

Your iPhone gets the icon when it connects. If you do not see the icon, open Mjolnir in full view and tap **Settings** there.

### High resolution

With High resolution, your iPhone sends a picture of 940 x 1080 pixels. The head unit makes this picture smaller for the screen.

Mjolnir also tells your iPhone that the screen is larger. The buttons and the text are then smaller, with more space for
the map and the widgets.

1. In CarPlay, tap the Mjolnir icon. Then tap **Settings**.
2. Tap **High resolution**.
3. Tap **Back**. Then tap **Open CarPlay**.

To go back, do these steps again.

### Odinforce

Odinforce makes the movement smoother when you scroll. It is always on. We measured approximately 55 pictures each second with Odinforce, and
approximately 30 without it.

### Share your logs

You can send the logs of Mjolnir to its developer.

1. In CarPlay, tap the Mjolnir icon. If CarPlay does not open, open Mjolnir in full view.
2. Tap **Settings**. Then tap **Share your logs**.
3. Tap **Share**. The head unit must have an internet connection.
4. The screen shows the name of your car, for example FALCON. Make a note of this name.
5. When you write to us about the problem, tell us this name.

If you do not have an internet connection, connect a USB stick. Then tap **Save to USB**. Mjolnir writes one text file into the folder
`Mjolnir-logs` on the stick.

Mjolnir sends this data:

* The logs of the last three runs, and the record of the last steps of Mjolnir. They show what Mjolnir did, when it did this, and where
  you touched the screen.
* The names of the files in the data folder of Mjolnir.
* A code that Mjolnir calculates from the VIN of your car (SHA-256). The code of your car is always the same. Mjolnir does not send the VIN.
  If Mjolnir cannot read the VIN, it uses a random number.
* The versions of Mjolnir and of the head unit, the settings of Mjolnir, and the type of the last problem.

The logs do not contain pictures or text from your iPhone. But if you typed in CarPlay, the touches can show what you typed.

Mjolnir sends logs only when you tap **Share**. If you sent logs before, Mjolnir asks the server for a message one time each day. It
then sends the code, the version of Mjolnir and the type of the last problem, but no logs.

The message shows on the page of Mjolnir. For example, it can tell you about a new version. To open Homebrew (SPAppstore) and update
Mjolnir, tap **Update**. To see the message again on a different day, tap **Later**. If there is a message when you open Mjolnir, CarPlay
opens after you tap **Later** or **OK**. If you do not tap a button for 10 seconds, CarPlay opens, and you see the message again on a
different day.

If Mjolnir does not know the CarPlay version of your car, it shows the button **Help us add your car**. Tap it and then **Share** to send
your logs. If the logs do not have all the necessary data, Mjolnir also sends a copy of the CarPlay software of your car. The page tells
you this before you tap **Share**. This software does not contain data about you or your iPhone.

Only the developer of Mjolnir can read the data. The server is from Cloudflare. It does not keep your internet address. If you want us to
remove your data, tell us the name of your car.

The server keeps the logs for a maximum of 90 days, and one line about each report for one year. It keeps the code and the name of your
car for one year after your last report. After that, the data stays in the backup of Cloudflare for 30 days.

### Changes

| Version | Change |
|---|---|
| 0.3.0 | CarPlay can open automatically when your car starts. You can use two fingers in Apple Maps. After the reversing camera, CarPlay could stay black. This is corrected. Odinforce is always on. The main page has only the buttons **Open CarPlay** and **Settings**, and Mjolnir keeps your settings. The closed tile shows your music. You can make a rescue USB stick. If the CarPlay page of your car stays on half of the screen, Mjolnir removes it. If Mjolnir does not know your car, you can help us add it. If your iPhone was connected during the update, disconnect it. Then connect it again. |
| 0.1.33 | If you use a wireless adapter for CarPlay, the CarPlay page of your car could close Mjolnir. This is corrected. |
| 0.1.32 | CarPlay opens 0.1 seconds faster. Mjolnir uses less memory. If a swipe starts outside CarPlay, CarPlay does not move. These changes are from dkholode. |
| 0.1.31 | Mjolnir also recognizes the CarPlay program of July 2018. If full view does not open, Mjolnir tries again automatically. |
| 0.1.30 | After the reversing camera or a call, Mjolnir stays open, also when it does not show CarPlay. |
| 0.1.29 | You can send the logs to the developer of Mjolnir or save them to a USB stick. If you sent logs, Mjolnir can show you a message, for example about a new version. |
| 0.1.28 | If your iPhone does not answer after it connects again, Mjolnir connects it a second time. |
| 0.1.27 | Mjolnir puts its icon in CarPlay. Tap it to open the menu. If your iPhone was connected during the update, disconnect it. Then connect it again. |
| 0.1.26 | High resolution gives more space to CarPlay. If your iPhone was connected during the update, disconnect it. Then connect it again. |
| 0.1.25 | The Odinforce button shows gold lightning. |
| 0.1.24 | Odinforce is on at the first start. Mjolnir stays open when your iPhone does not open CarPlay immediately. |
| 0.1.23 | Odinforce is a new function. |

The file `PORT-IHU30.md` in the source gives the technical data.

## Stormbreaker for IHU 3.0 (beta)

In the list of apps of your car, the name is **Storm Breaker**. It shows Maps from your iPhone on the **driver display** (DIM), between the gauges. When you turn this off, the map of your car comes back.
It can also show CarPlay in its tile on the home screen.

With version 0.1.8 in one car, the map was visible for 64 seconds, with 14 to 15 pictures each second. That version asked for 15.

New in version 0.5.2:

- **Text size.** When you change this setting, the map on the driver display changes immediately. You do not connect your iPhone again. This operates also while **Settings** is open.
- Some changes still need a new connection. An example is the change from **Largest** to **Normal**. Then the row tells you what to do.
- If your iPhone does not accept the new method, the app uses the old method again. Then you connect your iPhone again for each new size. It is possible that you must do this one time after the update.
- **Smaller turn box** and **High resolution** still need a new connection.
- **Wireless adapters.** The log now contains the model and the version that your adapter or your iPhone tells. This helps us to correct problems with adapters. The log does not contain the name of your iPhone.

Known problems:

- After some connections without the cable, your iPhone does not send the title. Then the bar shows the text of the car. Disconnect your iPhone and connect it again.
- With **Long names in parts**, the bar has space for approximately 15 letters in the first line and 13 in the second line. Wide letters can need more space.
- Google Maps ignores the switch **Smaller turn box**.
- The map on the driver display can stop for a short time when CarPlay opens, closes or changes its size.
- Some wireless adapters disconnect when the app connects the iPhone again. If CarPlay does not open, open the app first. Then connect the adapter.
- Some wireless adapters cannot show the driver display. If CarPlay does not open with your adapter, set **Driver display** to off.
- We have one report of a head unit that restarted while the faster method for the driver display was on. We do not know the cause.
- While the video chips draw only the driver display, a video from a USB stick can possibly not start. If this occurs, set **Driver display** to off.
- **Turn data for your iPhone** does not operate with some head units. Then the row tells you. Keep the switch off.
- We have one report of a head unit that restarted after the page of the app stopped. We do not know the cause. The log now shows where the page stopped.
- **Booster on the graphics chip** does not operate with some head units. Then the app uses the usual **Booster** automatically.

New in version 0.5.1:

- **Map colors.** When you change this setting, the map on the driver display changes immediately. You do not connect your iPhone again. With **Auto**, the map changes when your car changes between day and night. Some map apps can ignore this.
- **CarPlay.** The app gives each picture to the video decoder sooner.
- **Wireless adapters.** Some adapters show a page of their own before CarPlay opens. The app no longer closes when that page ends.

New in version 0.5.0:

- **Booster on the graphics chip (beta).** This is a new switch below **Booster**. It is off when you install this version. Set it to on, and the graphics chip of your head unit draws the pictures between those of your iPhone. The map moves in smaller steps than before. The switch operates at each **Text size**, and you do not connect your iPhone again.
- Set **Booster** to on first. If the graphics chip does not operate correctly, **Booster** continues as before. If your head unit restarts while the switch is on, the app can set it to off. Tap the switch to try again.

New in version 0.4.17:

- **Internal tests.** This version changes only the tests that help us to develop the app. All other functions are the same as in version 0.4.16.

New in version 0.4.16:

- **Internal tests.** This version changes only the tests that help us to develop the app. All other functions are the same as in version 0.4.15.

New in version 0.4.15:

- **Internal tests.** This version changes only the tests that help us to develop the app. All other functions are the same as in version 0.4.14.

New in version 0.4.14:

- **Clear messages.** If CarPlay does not open, the page now tells you that your iPhone does not answer. It gives one instruction. Before, two messages did not agree.
- **Better log.** If the page of the app stops, the log shows where it stopped. This helps us to find the cause.

New in version 0.4.13:

- **Turn data for your iPhone.** In version 0.4.12 and earlier, the row showed "This does not operate with your head unit" on some head units. We changed how the app sets this function. Set the switch to on, then disconnect your iPhone and connect it again.
- **Preparation for a better Booster.** These are internal changes. **Booster** operates as before.

New in version 0.4.12:

- **Booster.** In version 0.4.11 and earlier, the map sometimes went away when you set **Booster** to on. Now the map stays on the driver display. If your iPhone must connect again first, the row **Booster** tells you.
- **Driver display after an update.** The first connection after an update can show a slower map. Now you only disconnect your iPhone and connect it again to get the faster map. It is not necessary to start the app again.

New in version 0.4.11:

- **Turn data for your iPhone.** This new switch in **Settings** is for tests only, and it is off at the start. When it is on, your car tells your iPhone its speed and how fast it turns. Your iPhone then uses its own GPS. After you change the switch, disconnect your iPhone and connect it again. We do not know yet if the maps on your iPhone use this data.

New in version 0.4.10:

- **CarPlay when your car starts.** Sometimes your iPhone connected at the same time as the app started. The app then disconnected your iPhone without a reason, and CarPlay did not open. We corrected this.

- **The cable.** If your iPhone sends no picture after a new connection, the page now tells you to disconnect it after the first try. Before, the app tried a second time, and that took too long.

- **Text on the page.** The page said that your iPhone sent no picture, and also that it sent many pictures. We corrected this.

- **Home button.** When you close the home tile, the large logo does not come for a moment any more.

- **Your car.** The page **Driving** showed a turn rate that was too small. We measured the correct value in a car. The page now shows that value.

New in version 0.4.9:

- **Song below the map.** The artist is now in the first line. The title is in the second line.

- **The text of the car came back.** Sometimes the bar showed the text of the car again while music played. The app now writes the song again every 3 seconds. If the text of the car stays for a longer time, send your log.

- **Changes and the cable.** Some changes start only when your iPhone connects again: **Map colors**, **Text size**, **Smaller turn box** and **High resolution**. The page now tells you to disconnect your iPhone and connect it again. The app does not try this automatically, because it took too long. The same applies if you turn on **Driver display** or **Home tile** after CarPlay was open.

- **Booster.** Some pictures on the driver display had small squares with parts of letters. We think that Booster made them. The app now examines its additional pictures. It does not show a picture that is incorrect. If you see the squares again, send your log.

- **Position in the log.** This switch is for tests. The log now has more data about turns. Keep the switch off if you do not do a test.

New in version 0.4.8:

- **Siri with a short press.** In version 0.4.7, a short push on the voice button started the voice control of the car. The log from a car showed the cause, and this version corrects it. If Siri does not start, send your log.

- **Song below the map.** The second line showed the album. Now it shows the artist. The tile on the home screen had the same problem.

- **Long names in parts.** Each part can now have more letters. Thus the names have fewer parts.

- **Connection without the cable.** When you change **Map colors** or **Text size**, your iPhone connects again. If it does not answer, the app now tries a second time before it asks for the cable. This can take 20 seconds more.

New in version 0.4.7:

- **Siri with a short press.** In some conditions, the app did not see that you pushed the voice button. Then the voice control of your car started. This version also finds the push in those conditions. If Siri does not start, send your log.

- **GPS of your iPhone only.** This new switch in **Settings** is off at the start. When the car stands or moves backward, its GPS can give an incorrect direction. Then the arrow on the map can point the wrong way. Set the switch to on, and your iPhone uses its own GPS. It continues to get the speed from your car.

- **Map colors.** This new setting in **Settings** is for the map on the driver display. Select **Auto**, **Light** or **Dark**. **Auto** is the setting from before. Your iPhone connects again when you go back from **Settings**. Some map apps possibly do not use this setting.

- **Song below the map.** After an update in a parked car, the song did not show until your car wrote a new street. Now it shows after some seconds.

New in version 0.4.6:

- **More data in the log about songs.** If your iPhone plays a song and the app does not show it, the log now gives the cause. The log does not contain the name of the song.

New in version 0.4.5:

- **Song below the map operates again.** In version 0.4.4, a new check in the app was incorrect. Thus the app did not write a song below the map. This version does not have that check. **Long names in parts** also operates again.

New in version 0.4.4:

- **Long names in parts.** This is a new switch in **Settings**, below **Song below the map**. It is off at the start. If a title or an artist is too long for the bar, the bar shows it in parts, one time for each song. Then the start of the name stays.
- **Better logs for a dark map.** Some drivers tell us that the map on the driver display is always dark. The log now shows if your car tells the iPhone that it is night. If you have this problem, drive in daylight, and then use **Share your logs**.
- **Position in the log.** This is a new switch in **Settings**, below **Help**. It is for tests only and is off at the start. If the arrow in the map points in the wrong direction when you start to drive, set this switch to on. Your log then shows where your car is. After the drive, use **Share your logs**, and set the switch to off.
- **The log shows if your iPhone asks for the position of your car.** This line does not contain the position.
- **One more check.** The app writes a song below the map only if the program of the driver display is in its usual place.

New in version 0.4.3:

- **Song below the map without a wait.** Before, the song came only after you drove on a new street. Now the app shows it some seconds after the start, also in a parked car. If your car does not accept this, the song comes with the next street, as before.
- **The street is there for a shorter time.** When your car writes a new street, the song comes back immediately.
- **Directions come first.** If the navigation of your car shows directions, the song goes away. The app has more checks for this.

New in version 0.4.2:

- **Smooth driver display after an update.** After you installed a new version, the map on the driver display could be slow while CarPlay was not on the screen. This is corrected.
- **Full view comes back.** If you used CarPlay in full view, it opens in full view again. Before, the home button changed this to the home tile. To select the home tile, use the size button in CarPlay, or touch CarPlay in the tile.
- **New page in the open tile.** The page uses all of the tile and has larger buttons.
- **Siri with a short press.** This is a new switch in **Settings**. It is off at the start. Set it to on, and then push the voice button on your steering wheel for a short time to start Siri. A long press operates as before.

New in version 0.4.1:

- **Song below the map.** In version 0.4.0, this switch had no effect in the first car. The app did not know the version of the display program in that car, so it did nothing. Now the app knows this version.
- **Smaller turn box.** In one car with version 0.4.0, Google Maps ignored this switch. To get smaller text in Google Maps, use **Text size**.

New in version 0.4.0:

- **Smaller turn box.** This is a new switch in **Settings**. Your iPhone draws the next turn and the text on the driver display smaller, at approximately 80%. It counts when you tap **Back** and your iPhone connects again. Some map apps can ignore it.
- **Song below the map.** This is a new switch in **Settings**. The bar below the map on the driver display shows the title and the artist, in place of the street. The turn directions of your car stay more important. In a parked car, the song can come only after you drive on a new street.

The two switches are off at the start.

New in version 0.3.7:

- **CarPlay of your car.** In one car with version 0.3.6, the CarPlay page of the car opened when the iPhone connected, and Stormbreaker closed. The app could miss an answer of the iPhone while it did other work. It now does this work before that.
- **Text size** and **High resolution.** When you changed one of these, the map went away from the driver display. Now the map stays while you select. When you tap **Back**, your iPhone connects again automatically. Keep the cable connected.
- **Log.** The log shows separately how smoothly CarPlay moves in the home tile and in full view.

New in version 0.3.6:

- **Text size.** You can now make the streets and letters on the driver display smaller or larger. In **Settings**, move the slider to one of the five steps. With smaller letters, you see a larger area. **Smallest** operates only when **High resolution** is on. The slider replaces **Large text**.
- **Driver display.** The faster method is now always on. There is no switch for it. If your head unit restarts during its operation, the app uses the usual method until the next version.
- **Stops of the map.** In one car, the map on the driver display stopped again and again for approximately 0.2 seconds. The app now gets and draws the pictures of the map with a higher priority. This can make the stops shorter. The reversing camera and calls always come first.
- **Home tile.** You can see the gap below the icon bar again. From version 0.3.2 to 0.3.5, the home screen was in front of it.
- **Booster.** This is the new name of **Odinforce for DIM**. It operates only when **Text size** is **Normal**. It is off at the first start.
- **Wireless adapters.** The app now tells your iPhone which type of screen the driver display is. Some wireless adapters for CarPlay can need this.
- **Log.** The log shows where a stop of the map starts.

New in version 0.3.5:

- **CarPlay becomes smaller and larger.** In one car with version 0.3.4, the change was visible, but CarPlay became black for a short time. The app now keeps CarPlay above the home screen for one second after the move. The reversing camera and calls always come first.
- **CarPlay keeps its shape.** On the way to the tile, the app does not press CarPlay together. Only the upper edge of CarPlay moves.
- **Swipe in the tile.** In one car with version 0.3.4, this operated correctly. You can move your finger to the side in CarPlay, and the home screen keeps its page. This is now always on, and there is no switch for it.
- **Log.** The log shows what was on the display while the size changed.

New in version 0.3.4:

- **CarPlay becomes smaller and larger.** In one car with version 0.3.3, you saw CarPlay for less than 0.2 seconds of the change. Then the home screen covered it. The app now keeps CarPlay above the home screen until the change is complete, for a maximum of 1.5 seconds. The reversing camera and calls always come first.
- **Odinforce for DIM.** In one car, the map changed only approximately 14 times each second, and the iPhone sent most pictures two times. Version 0.3.3 made almost no pictures of its own. The app now puts its own pictures between the changes. When you drive slowly, the map moves only a little, and the app cannot add pictures. The map is approximately 0.1 seconds later than without this function. This switch is off at the first start.
- **Swipe in the tile (test).** You can move your finger to the side in CarPlay, and the home screen keeps its page. In one car, the head unit did not accept the method of version 0.3.3. Version 0.3.4 uses a different method. This switch is off at the first start. To try it, open **Settings**, and set **Swipe in the tile (test)** to on.
- **Log.** The log shows how often the map changes, and how far it moves.

New in version 0.3.3:

- **CarPlay becomes smaller and larger.** You can now see this. With version 0.3.2, the home screen of your car put a cover on CarPlay during the change. The app now shows CarPlay above the home screen for this time, for a maximum of 1.5 seconds. The reversing camera and calls always come first. This function is on if **Odinforce** is on.
- **Closed tile.** A tap on the closed tile now opens CarPlay where it was last: in the home tile, or in full view.
- **Odinforce for DIM.** In one car, the map did not move more smoothly with version 0.3.2. The video chips did not accept many of the pictures, and the app did not show all pictures from your iPhone. The app now makes its pictures in a different way, and shows each picture at the time that your iPhone gives. This switch is off at the first start.
- **Share your logs.** The page now tells you that Stormbreaker is sending your logs.
- **Log.** The log shows more data about the change of the size and about the pictures on the driver display.

New in version 0.3.2:

- **Black screen after the reversing camera.** In some cars, CarPlay stayed black for up to 17 seconds, or the CarPlay page of the car opened. The app now keeps the picture, or asks your iPhone at the correct time.
- **Swipe in the tile (test).** This is a new switch in **Settings**, and it is off at the first start. When it is on, you can move your finger to the left and right in CarPlay in the home tile. The home screen of your car then does not change its page. If you use a different app, or swipe outside the open tile, the home screen operates as before. If your head unit does not accept this, the switch goes off automatically.
- **Home tile.** CarPlay now also covers the small gray strip below the tile.
- **CarPlay becomes smaller and larger.** When you go to the home tile, CarPlay now becomes smaller on the screen until it is in the tile. When you go back, it becomes larger. The first time after each start, CarPlay goes to the tile in one step. This function is on if **Odinforce** is on.
- **Pinch to zoom is always on.** You can zoom with two fingers in Maps, and there is no switch for it now. Your iPhone gets the data the next time that it connects.
- **Driver display.** In one car, the driver display changed between the two maps again and again. This is corrected. The map also moves smoothly again sooner after the reversing camera.
- **Faster DIM (test).** We have one report of a head unit that restarted while this switch was on. We do not know the cause yet. If your head unit restarts while the switch is on, the app now sets it to off. The driver display continues with the usual method.
- **Full view.** If your head unit does not open the full view, the app asks for it again after half a second.
- **Odinforce for DIM.** If your head unit does not accept the pictures of the app, the app uses only the pictures from your iPhone. The log now shows which picture your head unit did not accept.
- **Log.** If CarPlay does not move when you touch it, the log shows this. If this occurs, disconnect your iPhone and connect it again. Then use **Share your logs**. The log also shows more data about the video chips.

New in version 0.3.1:

- **Driver display after the reversing camera.** The video chips now also draw the map when CarPlay is not on the middle display. Before, the map was slow there.
- **Smoother driver display.** The app waits less, and it does not discard good pictures.
- **Odinforce for DIM.** This is a new switch in **Settings**, and it is off at the first start. The app makes its own pictures between the pictures from your iPhone. Thus the map can move more smoothly. If the map is late, set the switch to off.
- **Home tile.** The picture of CarPlay stays on the screen while CarPlay goes into the tile and back. After the reversing camera, CarPlay comes into the tile faster.

New in version 0.3.0:

- **Faster DIM (test).** The map on the driver display can move more smoothly. To turn it on, open **Settings**. The app measures if your head unit accepts it. If it does not, the app uses the usual method again automatically. This switch replaces **Smooth display**: the video chips now always draw the driver display if they can.
- **Home tile.** CarPlay now fills all of the tile.
- **Pinch to zoom at any time.** You can change it while the driver display or the home tile is on. If your iPhone must connect again, that occurs automatically. The app keeps your choice for the next start.
- **After a phone call.** CarPlay comes back automatically, in full view or in the tile.
- **High resolution with the driver display.** If your iPhone does not send a map, the app asks for a smaller one the next time.
- **Music on the closed tile.** The title of the song stays there.
- **A new look for Your car.** Open doors and a tire with low pressure are gold in the picture of your car. The page also shows the climate for the driver. In **Driving**, you see the speed, the slope, the turn rate and the G-force.

New in version 0.2.0:

- **Driver display and home tile together.** You can turn on the two functions at the same time. The map from your iPhone stays on the driver display while CarPlay is in the tile.
- **A new menu.** The buttons are larger. The page **Settings** has all options. Move your finger up to see all of them.
- **CarPlay comes back.** If CarPlay was open when you left it, it opens again automatically. This is also so after a different app, and after you connect your iPhone again.
- **High resolution.** Your iPhone sends a larger picture. CarPlay is sharper, and its letters are smaller. This function comes from Mjolnir. It is off at the first start. You find it in **Settings**.
- **Your car.** This new page shows data of your car: range, fuel use, doors, tires and climate. It also shows speed, slope, G-force and height.
- **Music on the closed tile.** While Stormbreaker is closed, its tile shows the title and the artist of the music from your iPhone.
- **Icon in CarPlay.** The **Stormbreaker** icon is always in CarPlay, also when all other functions are off.
- **Corrections.** The processor draws the map on the driver display faster. In one car, Stormbreaker closed when the iPhone connected. This is corrected.

New in version 0.1.16:

- **More cars.** There are different versions of the CarPlay program in IHU 3.0 head units. Stormbreaker now also knows the version from July 2018. With this version, earlier versions of Stormbreaker did not open CarPlay. A comparison of the two programs shows that all parts it uses are the same. It did not operate in a car with this version yet.
- **Full view.** If your head unit does not open the full view immediately, the app asks for it again, two times at most. This comes from Mjolnir.
- **Log.** A line that was too long could stop a part of the app. This is corrected.

New in version 0.1.15:

- **Driver display without the cable.** If your iPhone was connected before you turned on the driver display, the app now connects it again automatically. Keep the cable connected. This is not always successful. If it is not, the page tells you to disconnect your iPhone and connect it again.
- **CarPlay opens when your car starts.** This is a new function, and it is off at the first start. To turn it on, tap **Open when your car starts: off** on the page of Stormbreaker. If two starts in a row are not successful, it turns off automatically.
- **A page for problems.** If the app cannot show its usual page, a small page tells you how to install the latest version.
- **Logs.** The log tells us more about an iPhone that does not answer after it connects again.

New in version 0.1.14:

- **Odinforce.** CarPlay moves more smoothly when you scroll. This function comes from Mjolnir. It is on at the first start. If the picture is not correct, open the page of Stormbreaker and tap **Odinforce**.
- **Reversing camera.** With version 0.1.13, the CarPlay page of the car could open after the reversing camera. This occurred on a computer, when the connection of the iPhone stopped and started again while the camera was on. Version 0.1.14 has a correction for this.
- **Driver display.** While the video chips draw, the app asks your iPhone for 60 pictures each second, not 30. This is a measurement. Apple Maps sends fewer pictures. With earlier versions it was approximately 22 each second.

New in version 0.1.13:

- **Home tile.** In one car, version 0.1.12 showed CarPlay in the tile, but CarPlay did not stay there. Version 0.1.13 has a correction for this.
- **Reversing camera.** With version 0.1.12, the CarPlay page of the car opened after the reversing camera. Now it stays closed while Stormbreaker is open and your iPhone is connected.
- **Smooth display.** With version 0.1.12, the video chips did not draw. The app did not accept the video of the iPhone. The processor drew approximately 10 pictures each second. Version 0.1.13 accepts this video.
- **Share your logs.** You can send the logs to the developer, or save them to a USB stick. If you sent logs, the app can show you a message.

New in version 0.1.12:

- **Smooth display.** The video chips of your head unit draw the driver display, not the processor. The app then asks your iPhone for 30 pictures each second. If the chips are not available, the processor continues. **Smooth display** is on at the start.
- **The app keeps your settings.** If the driver display is on when you close the app, it is on again at the next start. The app does not keep the settings of the home tile and of pinch to zoom.
- **After the reversing camera.** The app asks your iPhone for a new picture of the map immediately.
- **Light and dark.** The map changes softly between light and dark, also while the chips draw.

New in version 0.1.11:

- **Home tile.** CarPlay continues in the tile of Stormbreaker when you push the button for the home screen. You can use CarPlay there.
- **Pinch to zoom.** You can zoom with two fingers in Apple Maps in CarPlay. This needs iOS 26 or a later version. It operates in full view, and also with the driver display or the home tile.

New in version 0.1.10:

- **The menu is shorter.** The resize test, the size button, the test picture and the video test are not there. They gave their results on 28 December 2026. These results are in the `README.md` in the source.
- **An icon in CarPlay.** While one of these functions is on, CarPlay has an icon with the name **Stormbreaker**. Tap it to go back to the page of Stormbreaker. The driver display stays on.
- **Icon bar.** You can select the position of the bar with the app icons in CarPlay: automatic, at the bottom, or at the side of the driver.

All other functions come from Mjolnir 0.1.15.

**This is a beta. Use it at your own risk.** Version 0.1.16 ran in more than ten cars, versions 0.3.0 to 0.3.2 ran in some cars, and versions 0.3.3, 0.3.4, 0.3.6, 0.4.0 and 0.4.1 ran in one car. The results of the new parts of versions 0.4.2 to 0.5.2 come from tests on a computer.
The app writes some values into the display chip. One of them is the order of the pictures on the middle display. It also writes into the memory of the CarPlay program of your car. While CarPlay is in the open tile, it also writes into the memory of the home screen program. The app does not change the files of your car. A restart of the head unit removes all changes.

If a problem occurs, close the app. Then disconnect your iPhone and restart your head unit.

The log does not contain pictures of a map. But it contains times and technical data of your car. It also contains the model and the software version of your iPhone or your wireless adapter. Do not give the log to persons that you do not know.

### Before you start

1. Park the car.
2. Restart your head unit, if Mjolnir or a different version of Stormbreaker was open.
3. Open Stormbreaker. The full view opens automatically. If it does not open, tap **Open full view**.

Only one of the apps Stormbreaker and Mjolnir can operate at a time.

### How to use the driver display

1. Make the map of your car visible between the gauges.
2. If you want smaller or larger streets and letters, tap **Settings**. Move the slider **Text size**. Then tap **Back**.
3. If you want a different position for the icons in CarPlay, tap **Settings**. Then tap **Icon bar**. The text changes from **Auto** to **Bottom** and then to **Side**. Then tap **Back**.
4. Set **Driver display** to on.
5. If your iPhone is not connected, connect it. If it is already connected, it connects again automatically. Keep the cable connected. This can take 30 seconds. CarPlay opens automatically. If the page tells you to disconnect your iPhone, disconnect it. Then connect it again. Your iPhone gets the settings from steps 2 and 3 only when it connects.
6. Open Apple Maps in CarPlay. Start a route, if possible. Then look between the gauges.
7. Tap the **Stormbreaker** icon in CarPlay. If you do not find it, push the button for the home screen. Then open the full view again.
8. The page has buttons for the scale, the view, the arrival time and the compass. Tap each one, and look between the gauges after each tap.
9. To stop, set **Driver display** to off on the same page. The map of your car must come back.

At the next start, only steps 1, 5 and 6 are necessary. Open Stormbreaker first, and connect your iPhone after that.

If the head unit is much too slow for the map, the map of your car comes back for some seconds. Then the map from your iPhone is there again.

### How to use the home tile

1. Set **Home tile** to on.
2. If your iPhone is not connected, connect it. If it is already connected, it connects again automatically. Keep the cable connected. This can take 30 seconds. CarPlay opens automatically in full view. If the page tells you to disconnect your iPhone, disconnect it. Then connect it again.
3. Push the button for the home screen. CarPlay continues in the tile.
4. To go to full view, tap the resize button of your iPhone in CarPlay. If there is no resize button, tap the **Stormbreaker** icon in CarPlay.
5. To stop, go to full view and tap the **Stormbreaker** icon in CarPlay. Then set **Home tile** to off.

**Driver display** and **Home tile** can be on at the same time. If you turn on the second one later, your iPhone connects again one time.

### How to use pinch to zoom

1. Tap **Settings**. Set **Pinch to zoom** to on. Then tap **Back**.
2. If your iPhone is not connected, connect it. If it is already connected, it connects again automatically. Keep the cable connected. CarPlay opens automatically. If the page tells you to disconnect your iPhone, disconnect it. Then connect it again.
3. Open Apple Maps in CarPlay, and move two fingers apart.

If CarPlay ignores your fingers, set **Pinch to zoom** in **Settings** to off. Then disconnect your iPhone and connect it again.

### How to share the logs of Stormbreaker

You can send the logs of Stormbreaker to its developer.

1. Open Stormbreaker in full view. If CarPlay is open, tap the **Stormbreaker** icon in CarPlay.
2. Tap **Settings**. Then tap **Share your logs**.
3. Tap **Share**. The head unit must have an internet connection.
4. The screen shows the name of your car, for example FALCON. Make a note of this name.
5. When you write to us about the problem, tell us this name.

If you do not have an internet connection, connect a USB stick. Then tap **Save to USB**. Stormbreaker writes one text file into the folder
`Stormbreaker-logs` on the stick.

Stormbreaker sends this data:

* The logs of the last three runs, and the record of the last steps of Stormbreaker. They show what Stormbreaker did, when it did this, and where
  you touched the screen.
* Technical data of the driver display and of the home tile. For example, it shows how many pictures came, and what your iPhone answered about their size.
  Stormbreaker removes the hardware address of your iPhone.
* The model and the software version that your iPhone or your wireless adapter tells. Stormbreaker does not send the name of your iPhone.
* The names of the files in the data folder of Stormbreaker.
* A code that Stormbreaker calculates from the VIN of your car (SHA-256). The code of your car is always the same. Mjolnir uses the same code, thus your car has
  one name for the two apps. Stormbreaker does not send the VIN. But a person who has the code and tries many VINs can find the VIN of your car. If Stormbreaker cannot read the VIN, it uses a random number.
* The versions of Stormbreaker and of the head unit, the settings of Stormbreaker, and the type of the last problem.

Apart from this data, the logs do not contain pictures, text or places from your iPhone. They contain the colors of a small number of points, to find problems with the
picture. If you typed in CarPlay, the touches can show what you typed.

Stormbreaker sends logs only when you tap **Share**. If you sent logs before, Stormbreaker asks the server for a message one time each day. It
then sends the code, the version of Stormbreaker and the type of the last problem, but no logs.

The message shows on the page of Stormbreaker. For example, it can tell you about a new version. To open Homebrew (SPAppstore) and update
Stormbreaker, tap **Update**. To see the message again on a different day, tap **Later**. If there is a message when you open Stormbreaker, CarPlay
opens after you tap **Later** or **OK**.

Only the developer of Stormbreaker can read the data. The server is from Cloudflare. It does not keep your internet address. If you want us to
remove your data, tell us the name of your car.

The server keeps the logs for a maximum of 90 days, and one line about each report for one year. It keeps the code and the name of your
car for one year after your last report. After that, the data stays in the backup of Cloudflare for 30 days.

To send logs or to ask for a message, Stormbreaker opens the firewall of the head unit. It opens TCP port 443 for secure connections and
UDP port 53 to find the address of its server. After that, it closes the firewall again.

The log is in `\HDD3\homebrew\logs\Stormbreaker`. The `README.md` in the source tells you what each result means.

The decoder for the map is from [FFmpeg](https://ffmpeg.org) (LGPL 2.1). The method for the map comes from [Sensus-CarPlay-Core](https://github.com/nis057489/Sensus-CarPlay-Core).
[Android Auto+](https://github.com/aaayd/SensusAndroidAutoPlus) showed first that a live map operates between the gauges of an IHU 3.0.

Every version is in `packages/`, and its buildable source with the licenses in `sources/`.

## License

The apps in this repository are free software. They are under the [GNU General Public License, version 2](LICENSE). There is no warranty.

Some parts have a different license:

* `ihu/` contains the build tools by [aaayd](https://github.com/aaayd/SPAppstore). They are under the
  [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0). You must not use them for commercial purposes.
* `ihu/openihu/` is from [OpenIHU](https://github.com/x119/OpenIHU), under the MIT license.
* The map decoder of Stormbreaker is from [FFmpeg](https://ffmpeg.org), under the LGPL 2.1.
* The code for the hardware decoder (`graph30.c`) is from [Android Auto+](https://github.com/aaayd/SensusAndroidAutoPlus), under the GPL 3.0.
  aaayd, the owner of Android Auto+, permitted the use of this file in Mjolnir and Stormbreaker under version 2.

Each file in `sources/` contains the license texts. `NOTICE.txt` in the source gives the names of the authors.

## For the maintainer

`repo-tool.py` is in the `tools` folder of SPAppstore; `docs/repositories.md` there explains it.

    python repo-tool.py add    . path/to/app-folder --version 1.0.0 --summary "What it does"
    python repo-tool.py check  .
    python repo-tool.py test   .        # installs every app with the real Store service, on a PC
    python repo-tool.py remove . "App name"

Commit `spappstore.json` and `packages/` and push: the Store reads the published files.
