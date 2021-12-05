Reidar started as an idea to build a better rig for playing darts, after some of the walls around the current dart boards were getting a bit damaged.

## The Pitch
During a [Shipit Inspired Day](https://www.atlassian.com/company/shipit) at [Sportradar](https://sportradar.com) the intial pitch was created:
> We're planning to build a darts stand. The main idea is to be able to use this stand to hold local office tournaments and playoffs (instead of going to a local pub or the small space in the office). We will need to decide on the design and get a budget approved. Once that is done we'll need to go and buy required materials.

We had also found a couple of existing projects which we used as inspiration to get started, and figure out the basic structure of the build
* [How to build an outdoor dartboard stand](https://diyprojects.ideas2live4.com/2017/10/08/how-to-build-an-outdoor-dartboard-stand)
* [Dart Board Stand](https://imgur.com/a/ZwXnI#iqM0RPK)
* [Dart Light](http://www.instructables.com/id/Dart-Light/)

## The Build
Starting out we didn't know how much we would be able to accomplish in the alloted 24 hours, so we started quite conservative with the must have features:
* Must have sufficient space for missing around the board
* [Oche](https://en.wikipedia.org/wiki/Oche) should be built up, to provide a easy permanent throwing line
* Should be portable, as we want to be able to "easily" move it to different locations

Getting the intial build together was quite fast, and in a few hours we had created the initial structure

<img src="images/reidar/progress_1.jpg" alt="Building Progress 1" width="200px"/>

At this point we figured we would have sufficient space and time to add in two monitors to the build, which would be perfect for running `kcapp`and playing games. `kcapp` had not been tested on dual monitors, but by zooming in it splits perfectly for an even number of players (improved support for odd number of players was [added later](https://github.com/kcapp/frontend/commit/a5c7a37f706db06b12da77eb362e52eedaee7234))

<img src="images/reidar/kcapp_split_screen.jpg" alt="kcapp Split Screen" width="200px"/>


Two holes were cut to fit 24-inch monitors below the board, and a horizontal support was added in the back for the monitors to sit on, as well as hold them in place.

<img src="images/reidar/progress_2.jpg" alt="Bulding Progress 2" width="200px"/>

Since we knew that players of all skill levels would be playing on this setup, we went out and bought two pieces of 4mm thick Acrylic glass to put in front of each of the monitors. In hindsight this was a _very_ good decision, as 3 years later we had to replace both of the acrylic glass protectors with new ones. Although during "normal" play the risk for creating such damage is basically non-existent, some people get creative in their throwing...
A bad decision was that we glued them in place, so when we replaced them we also switched to screws so replacing them in the future will be even easier.

<img src="images/reidar/glass_damage_1.jpg" alt="Damaged Glass" width="200px"/>
<img src="images/reidar/glass_damage_2.jpg" alt="Damaged Glass" width="115px"/>

To add some color we covered the upper part of the stand with a black fabric, since we didn't want to deal with painting it. This also turned out to be a good decision, since darts hitting painted wood leaves marks and chips the paint. The oche and bottom part was later painted, and it has been repainted multiple times to cover that up. While the fabric and upper part still look as good as new.

<img src="images/reidar/progress_3.jpg" alt="Bulding Progress 3" width="200px"/>

After 24 hours the build was pretty much done, and all the initial goals we set out to meet were completed. With the "portable" part being solved by adding some small wheels on the back of it, but it required 2+ people to move.

<img src="images/reidar/progress_4.jpg" alt="Bulding Progress 4" width="200px"/>

## The First Result
The final build after ~24 hours:

<img src="images/reidar/v1_front.jpg" alt="V1 Build Front" width="200px"/>
<img src="images/reidar/v1_back.jpg" alt="V1 Build Back" width="200px"/>

## The Improvements
After using the setup for a while, we realized there was still a lot of potential to improve what we had created, and some time was spent to add new features.

A light ring was built and mounted around the board. It has bright white LEDs pointing onto the board, as well as a ring of colored LEDs. Two more colored LED strips were also added along the bottom, and under the oche towards the floor. To control it all a [Raspberry Pi](http://raspberrypi.com) was added and [kcapp-color-switcher](https://github.com/kcapp/colors) library was created to switch the color based on what each player configured in `kcapp`, as well as blinking the lights on checkouts.

## The Second Version
Freshly painted and all lights mounted

<img src="images/reidar/v2_front.jpg" alt="V2 Build Front" width="150px"/>
<img src="images/reidar/v2_back.jpg" alt="V2 Build Back" width="150px"/>
<img src="images/reidar/v2_board.jpg" alt="V2 Board Closeup" width="150px"/>

## The Third Version
After playing _a lot_ of matches, even more ideas came up for improvements and new features.

One thing we had discovered during tournament play, was that mounting a microphone behind the board to get a better "thump" when throwing added a lot of value. A [Behringer Xenyx Q502USB](https://www.amazon.de/dp/B008O516JW) sound mixer was purchased, together with a [Shure SM57](https://www.amazon.de/dp/B0000AQRST) microphone mounted on the back. This also gave us an `aux` input for music, and better options for mixing sound.

We also needed to re-wire the LED lights, and in the process, a bigger box was mounted on the back to contain the Raspberry Pi, LED strip power bricks and the LED controllers.

<img src="images/reidar/brain_mounted.JPG" alt="Dart Reidar Brain" width="300px"/>

---
## Parts
### General
* [Dell OptiPlex 3040 Micro Computer](https://i.dell.com/sites/doccontent/shared-content/data-sheets/en/Documents/ecemea-optiplex-3040-technical-spec-sheet.pdf)
* 2x [Dell G2410t 24" Monitors](https://www1.la.dell.com/pr/en/corp/peripherals/monitor-dell-g2410/pd.aspx?refid=monitor-dell-g2410&s=corp)
    * 1x connected via HDMi
    * 1x connected via Display Port
* `4mm` Acrylic glass
* [Raspberry Pi 3B+](https://www.raspberrypi.org/products/raspberry-pi-3-model-b-plus/)

### Network
* [MirkoTik RB2011iL-IN](https://mikrotik.com/product/RB2011iL-IN)

### Lights
* `12v` White LED Lightstrip
* `12v` Colored LED Lightstrip
* `24v` Colored LED Lightstrip
* 3x [IRLZ34N](https://www.amazon.de/dp/B01FUSPK74)
* 4x Generic Light switches

### Sound
* [Shure SM57](https://www.amazon.de/dp/B0000AQRST)
* [Behringer Xenyx Q502USB](https://www.amazon.de/dp/B008O516JW)
* Sony SRS-D9 2.1 Sound System

### Tablet
* [Nexus 10 Tablet](https://en.wikipedia.org/wiki/Nexus_10)
* [AboveTEK Long Arm Tablet Holder](https://www.amazon.de/dp/B0743NYTB5)

### Input
* [Wireless Numeric Keypad](https://www.amazon.de/dp/B00KYPJAMK)
* [Unicorn Smartboard](https://www.unicornsmartboard.com/smartboard.html)
* [Logitech K400 Plus Wireless Touch Keyboard](https://www.logitech.com/en-us/products/keyboards/k400-plus-touchpad-keyboard.920-007119.html)
* [ACR122U NFC Reader](https://www.acs.com.hk/en/products/3/acr122u-usb-nfc-reader/)

<img src="images/reidar/reidar_logo.jpg" alt="Dart Reidar Logo" width="500px"/>