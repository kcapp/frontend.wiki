# Dart-Reidar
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
[[/images/reidar/progress_1.jpg|Building Progress 1]]

At this point we figured we would have sufficient space and time to add in two monitors to the build, which would be perfect for running `kcapp`and playing games. `kcapp` had not been tested on dual monitors, but by zooming in it splits perfectly for an even number of players (improved support for odd number of players was [added later](https://github.com/kcapp/frontend/commit/a5c7a37f706db06b12da77eb362e52eedaee7234))
[[/images/reidar/kcapp_split_screen.jpg|kcapp Split Screen]]

Two holes were cut to fit 24-inch monitors below the board, and a horizontal support was added in the back for the monitors to sit on, as well as hold them in place.
[[/images/reidar/progress_2.jpg|Bulding Progress 2]]

Since we knew that players of all skill levels would be playing on this setup, we went out and bought two pieces of 4mm thick Acrylic glass to put in front of each of the monitors. In hindsight this was a _very_ good decision, as 3 years later we had to replace both of the acrylic glass protectors with new ones. Although during "normal" play the risk for creating such damage is basically non-existent, some people get creative in their throwing...
A bad decision was that we glued them in place, so when we replaced them we also switched to screws so replacing them in the future will be even easier.
[[/images/reidar/glass_damage_1.jpg|Damaged Glass]]
[[/images/reidar/glass_damage_2.jpg|Damaged Glass]]

To add some color we covered the upper part of the stand with a black fabric, since we didn't want to deal with painting it. This also turned out to be a good decision, since darts hitting painted wood leaves marks and chips of the pain. The oche and bottom part was later painted, and it has been repainted multiple times to cover that up. While the fabric and upper part still look as good as new.
[[/images/reidar/progress_3.jpg|Bulding Progress 3]]

After 24 hours the build was pretty much done, and all the initial goals we set out to meet were completed. With the "portable" part being solved by adding some small wheels on the back of it, but it required 2+ people to move.
[[/images/reidar/progress_4.jpg|Bulding Progress 4]]

## The First Result
The final build after ~24 hours:
[[/images/reidar/v1_front.jpg|V1 Build Front]]
[[/images/reidar/v1_back.jpg|V1 Build Back]]

## The Improvements
After using the setup for a while, we realized there was still a lot of potential to improve what we had created, and some time was spent to add new features.

A light ring was built and mounted around the board. It has bright white LEDs pointing onto the board, as well as a ring of colored LEDs. Two more colored LED strips were also added along the bottom, and under the oche towards the floor. To control it all a [Raspberry Pi](http://raspberrypi.com) was added and [kcapp-color-switcher](https://github.com/kcapp/enhancements/tree/master/color-switcher) library was created to switch the color based on what each player configured in `kcapp`, as well as blinking the lights on checkouts.

## The Second Version
Freshly painted and all lights mounted
[[/images/reidar/v2_front.jpg|V2 Build Front]]
[[/images/reidar/v2_back.jpg|V2 Build Back]]
[[/images/reidar/v2_board.jpg|V2 Board Closeup]]

## The Third Version
After playing _a lot_ of matches, even more ideas came up for improvements and new features.

One thing we had discovered during tournament play, was that mounting a microphone behind the board to get a better "thump" when throwing added a lot of value. A [Behringer Xenyx Q502USB](https://www.amazon.de/dp/B008O516JW) sound mixer was purchased, together with a [Shure SM57](https://www.amazon.de/dp/B0000AQRST) microphone mounted on the back. This also gave us an `aux` input for music, and better options for mixing sound.

We also needed to re-wire the LED lights, and in the process, a bigger box was mounted on the back to contain the Raspberry Pi, LED strip power bricks and the LED controllers.
[[/images/reidar/brain_mounted.jpg|Dart Reidar Brain]]

---
## Parts
### General
* Dell Computer
* 2x 24" Dell Monitors
    * 1x HDMi
    * 1x Display Port
* 4mm Thick Acrylic glass
* [Raspberry Pi 3B+](https://www.raspberrypi.org/products/raspberry-pi-3-model-b-plus/)

### Network
* [MirkoTik RB2011iL-IN](https://mikrotik.com/product/RB2011iL-IN)

### Lights
* 12v LED White Lightstrip
* 12v LED Colored Lightstrip
* 24v LED Colored Lightstrip
* 3x [IRLZ34N](https://www.amazon.de/dp/B01FUSPK74)
* 4x Generic Light switches

### Sound
* [Shure SM57](https://www.amazon.de/dp/B0000AQRST)
* [Behringer Xenyx Q502USB](https://www.amazon.de/dp/B008O516JW)
* Generic 2.1 Sound System

### Tablet
* [Nexus 10 Tablet](https://en.wikipedia.org/wiki/Nexus_10)
* [AboveTEK Long Arm Tablet Holder](https://www.amazon.de/dp/B0743NYTB5)

### Input
* [Wireless Numeric Keypad](https://www.amazon.de/dp/B00KYPJAMK)
* [Unicorn Smartboard](https://www.unicornsmartboard.com/smartboard.html)
* Wireless Logitech Keyboard

[[/images/reidar/reidar_logo.jpg|Dart Reidar Logo]]