## Changelogs
Changelog for each component can be found here
* [Frontend](https://github.com/kcapp/frontend/blob/develop/CHANGELOG.md)
* [API](https://github.com/kcapp/api/blob/develop/CHANGELOG.md)
_________________

# v2.10.0
## General
### Reworked Player Progression
[[/images/latest_changes/2.10.0/player_progression.png|Player Progression]]
Player progression has been completely reworked! Instead of being grouped by week, legs are now bucketed in chunks (10, 25, 50 or 100), giving a much clearer and more consistent view of a player’s development over time. You can now also filter progression by starting score, `1v1` only or only official matches directly in the frontend, making analysis even more powerful and personalized.

### Leaderboards by Match Type
Another new leaderboard page lets you view the top players across various match types. Want to know who's dominating Cricket, 501, or Shanghai? Now you can!

### New Badge: "Still Reigning"
The new `"Still Reigning"` badge rewards players who survive a Kill Slayer attempt, proving their worth and dominance. Long live the king!

[[/images/latest_changes/2.10.0/badge_still_regining.png|Still Reigining Badge]]

## Changed
### When switching the match type during setup, the match mode will now default to **`No Sets`** for a smoother experience.

## Fixed
### Tournaments can now be filtered by location properly again.
### `Max Rounds` legs no longer overwrite previous leg results, and the max rounds dialog now correctly shows when a player busts on their last darts.
### Highest checkout no longer incorrectly includes legs played with `Max Rounds`.
### Tournament played matches are now sorted to the top of the match list.
### Fixed an issue where adding a player to a tournament would fail when no more players were available.
### Bye matches are now excluded from the tournament overview.
### Tournament playoffs now correctly track the current player.
### Badge statistics now correctly ignore the current in-progress leg.
### Fixed display of `170` and `Around the World` statistics.

# v2.9.0
## General
### New Leaderboard Page
[[/images/latest_changes/2.9.0/leaderboard_page.png|Leaderboard Page]]
A brand new **Leaderboard** page has been introduced, allowing for a clearer and more engaging way to track rankings and top performers.

This is using the players last X (50 by default) legs as a metric, and only shows players who have played in the last Y weeks (2 by default). The defaults can be adjusted by changing the `leaderboard_active_period_weeks` and `leaderboard_last_legs_count` values in `match_default` in the 

### Kingslayer Badge
[[/images/latest_changes/2.9.0/kingslayer_badge.png|Kingslayer Badge]]

With the new leaderboard there is also a new sought after badge, `Kingslayer`! You can challenge the current king in any location to a match, and if you beat them and have a higher average, you will earn this badge. It's also not limited to one, so you can slay as many kings as possible!

**Note**: Make sure to select the new `Kingslayer Challenge` mode when playing to earn the badge.

### Inactive players can now be added via ID
Players come and players go, but sometimes players also return. Have you ever wanted to play a match against a inactive player? Well now it's much easier!

When starting a match, it's now possible to also enter the ID of a inactive player and add them to the match

### Tournament: "Seasons" and "Tournaments"
[[/images/latest_changes/2.9.0/create_tournament.png|Create Tournament]]
A long requested feature ([#104](https://github.com/kcapp/frontend/issues/104)) has been "mini-tournaments", which are now fully supported. 

To still be compatible with the longer tournaments, you can now either have a "Season" (long running) or "Tournament" (short) intended to be for those quick one offs.

### Tournament: Statistics Enhancements
[[/images/latest_changes/2.9.0/tournament_standings.png|Tournament Standings]]
Tournament standings have also gotten a upgrade. It will now on the bottom for each group show a summary of the group performance, easily allowing you to compare your statistics to the avg. of the group, and more easily compare groups against eachother.

There is also a new toggle of `Per Leg` / `Total` to see `60+`, `100+`, `140+`, `180s` on a per leg or total thrown basis, which also makes it easier to compare than the old total.

On statistics page you can now also chose beetween seeing only the unique best performances per player, or overall top performances.

### Remote Start Matches
In certain setups with setups that are not easy to navigate with a mouse, it's now possible to remote start matches on a given venue without having to physically interact with it. Enable the feature on each venue/board and get to throwing!

### Totals view added per group in the Tournament Overview

### Voice announcements on the Spectate page now persist after reloads

## Changed
### Developer Badge Upgrade: Now includes the Git commit of each developer for better tracking.
### Fixed a bug where matches weren’t correctly forwarded back to the main screen.

# v2.8.0
## General
### New `170` Game Type
A new game type has been added: `170`. This game type challenges you to take out a score of 170 with 9 or fewer darts.

### Badges Page and More Badges!
[[/images/latest_changes/2.8.0/badges_page.png|Badges Page]]
Badges have become another fun way to track your progress in kcapp. There’s now a dedicated "Badges" page, giving you a complete overview of all badges and showing how many players have unlocked each. Combined with a lot of new badges to earn, this makes tracking achievements more enjoyable and competitive than ever!

### Tournament Enhancements: Predictor, Generation and DPL Metric
[[/images/latest_changes/2.8.0/tournament_improvements.png|Tournament Improvements]]
Tournaments get a major upgrade this version. A new Tournament Predictor helps you gauge outcomes and make strategic decisions. On top of that, you can now generate tournaments directly from the frontend, streamlining the entire setup process. Also, a new "Darts Per Leg" (`DPL`) metric is introduced, giving a more insightful measure of performance across each tournament.

### Personalization and Control
[[/images/latest_changes/2.8.0/tts_voice_selection.png|TTS Voice Selection]]
Fine-tune your playing environment with new options:
- Configure which Text-to-Speech (TTS) voice to use per venue.
- Adjust volume and toggle features like "Auto Busting" and "Auto Leg Finish" right from the frontend.
- Set default options for starting matches, enabling quicker setups.

### Other Highlights
- Convenient scoring for checkouts: press `55<Enter>` on the numpad to score the current required checkout
- "Hold For triple" scoring: holding down a  score buttons lets you quickly add the same dart three times.
- Support for `Max Rounds` in x01, introducing time or throw-limited matches.
- Performance and usability improvements across the board, including better handling of player Elo displays and match presets.

## Changed
### Less clutter when viewing old matches: `Rematch` and `Undo Leg Finish` buttons are now hidden on old legs.
### Elo is no longer displayed for players with Elo <1000, keeping leaderboards tidy.
### For `Around the World` and `Shanghai`, the multiplier now counts as points, aligning these game modes with other standard rules.

## Fixed
### Corrected player Elo changelog display issues.
### Fixed issues where some matches wouldn’t start correctly if certain venue configurations were selected.
### Various minor fixes and tweaks to ensure a smoother experience.

# v2.7.0
## General
### Player Badges
[[/images/latest_changes/2.7.0/player_badges.png|Player Badges]]
A feature that has been planned for a long time is finally here!

Players can now earn badges for various achievements they accomplish when playing darts. Anything from hitting high scores, playing in tournaments and supporting kcapp.

Thanks to [Chmieloo](https://github.com/Chmieloo) for help creating the initial badge template!

### Player "Explore"-tab
[[/images/latest_changes/2.7.0/player_explore.png|Player Explore]]
On Player statistics page there is now a new tab "Explore" which allows you to explore a lot of data related to throws done. You can select a first, and optional second, dart and it will show you what is the most common following darts thrown after that.

### Support for Tournament Presets and Generation
Generation of simple tournaments is now possible, making it easier to quickly create a tournaments. It supports a single group stage with upto two groups, and then single elimination knockout second stage, automatically created from the results of the group stage.

### Automatically start next leg without reload
### Support for `Any` and `Master` out for x01
### Simplified input for x01 legs


# v2.6.0
## General
### More Bot difficulties to chose from
Beginner players might face a hard time against the "Easy" bot, so "First Time" and "Very Easy" bots were added. At the same time, more experienced players might easily beat "Medium" but have issues against "Hard" so "Challening" was added

## Changed
### Switched `Invalid Score` to simple notification
[[/images/latest_changes/2.6.0/invalid_value.png|Invalid Value]]
No more annoying popup needing to be clicked away. Invalid values will now just be a notification appearing in the bottom right

### Better handling for bluetooth keyboards on Android

# v2.5.0
## General
### Options to disable subtraction of score per dart and checkout guide
[[/images/latest_changes/2.5.0/player_option.png|Player Option]]
By default each dart entered is subtracted from a players score. This can now be configured per player, and can be disabled to only show the score after all three darts have been thrown.

There is also an option to disable the "Checkout Guide"

### Support for mulitple legs in Practice matches
Bots now support playing multiple legs, so now you can practice multiple legs against bots

### Allow undoing of visits when playing against kcapp-bot

## Changed
### Improved checkout suggestions for x01

## Fixed
### Issue with Mock-Player Bots (Contributed by [@iluni](https://github.com/lluni))
### Issue where bots would get stuck in infinite loop

# v2.4.0
## General
### New Game Type: Scam
* [Wiki](https://github.com/kcapp/frontend/wiki/Games#types)
[[/images/latest_changes/2.4.0/game_type_scam.png|Game Type Scam]]

### Additional Tournament statistics
[[/images/latest_changes/2.4.0/tournament_statistics.png|Tournament Statistics]]

### Voice announcements for Cricket
Cricket will now announce `marks` hit as well as points scored

## Changed
### Set correct venue when warmup starts
### More vocal announcements
### Show JDC Shirt on Spectate page
### Lots of minor bugfixes and improvements

# v2.3.0
## General
### Match Presets!
[[/images/latest_changes/2.3.0/match_presets.png|Match Presets]]
Presets can now be configured for popular setups of game types, modes and starting scores, to quickly start matches.

### Easier switching of players
Order of players can now more easily be changed using on the keyboard by pressing `Tab` before any darts are thrown. For two players it will automatically swap them, and for >2 the order dialog will be shown

### New Simplified button
[[/images/latest_changes/2.3.0/simplified_buttons.gif|Simplified Buttons]]
An alternative simplified button layout for easier scoring on mobile devices

### Allow closing modals with Backspace button for easier navigation
### Show current shirt color for each player during JDC Practice

## Changed
### Only show Elo for players with >5 tournament matches played
### Additional voice announcements for scores JDC Practice


# v2.2.0
## General
### Support for player `Smartcards`
Players can now configured a `Smartcard` `UID` from the edit page. This can be manually entered, or by using a `NFC Reader` and scanning a card/NFC tag.Scanning cards on the home page will add the player to the match. For additional details see [kcapp/nfc](https://github.com/kcapp/nfc)

### Spectate page for a venue
New page `/venues/<id>/spectate` which allows you to spectate all matches being played at a given venue, forwarding from one to the next when previous one finishes

### New button to go to the next match in a tournament
### Additional custom voice announcments

## Changed
### Support for other game types in `OBS` view
### Don't show `Rematch` on tournament matches
### Improvements to Screensaver

## Fixed
### Correctly update `Tic-Tac-Toe` board
### Correctly handle undo in `OBS` view

#### Changed
- Support for other games types in OBS view
- Filter out "placeholder"-players on tournament overview page
- Correctly handle empty string vocal names


# v2.1.0
## General
### New Game Type: Knockout
* [Wiki](https://github.com/kcapp/frontend/wiki/Games#types)
[[/images/latest_changes/2.1.0/game_type_knockout.png|Game Type Knockout]]

### New Game Type: JDC Practice Routine
* [Wiki](https://github.com/kcapp/frontend/wiki/Games#types)
[[/images/latest_changes/2.1.0/game_type_jdc_practice.png|Game Type JDC Practice]]
[[/images/latest_changes/2.1.0/game_type_jdc_practice_result.png|Game Type JDC Practice Result]]

### New Game Mode: Best of 2 (Shootout)
This is a new mode which will first play two games of the given game type, and if it ends with `1 - 1`, a third game is created of type `9 Dart Shootout` to determine the winner.

### Statistics for `X01 Handicap`
Separate statistics for players and all time for the `X01 Handicap` game type

### Buttons to filter players by name on Controller
When using a tablet controller to start matches, it now has buttons added to filter by the first name of players, to easier find the ones you are looking for

### Fullscreen buttons only on Controller

## Changed
### Removed announcement of `0` score in `Cricket`
### Handle draw for 9 Dart Shootout between two players
Previous `9 Dart Shootout` matches would not correctly handle draw, and instead give the win to the first player. This update correctly supports draw in shootout, but only between two players.

## Fixed
### Toggle Camera button to remove stream when not available
### Rendering bug when opening finished `Bermuda Triangle` matches
### Bug which allowed setting triple `Bull`
### Avoid forwaring on venue matches when already on the page
### Disable warmup button after first press
### `Continue match` from Controller if any match contained a bot
### Score incorrectly shown as not reset in `Gotcha`
_________________

# v2.0.0
Migrating from `v1 => v2` requires some manual steps. See [migration guide](https://github.com/kcapp/frontend/wiki/Migration-Guide) for details.

## General
### Custom In-game Announcer!
Instead of using the Browser `Text-To-Speech` feature to read out scores and announcements, now most announcements will be done by proper announcements!
For certain parts which are not pre-recorded (player names for example) text-to-speech will still be used.

### New Game Type: Kill Bull
* [Wiki](https://github.com/kcapp/frontend/wiki/Games#types)
[[/images/latest_changes/2.0.0/game_type_kill_bull.png|Game Type Kill Bull]]

### New Game Type: Gotcha
* [Wiki](https://github.com/kcapp/frontend/wiki/Games#types)
[[/images/latest_changes/2.0.0/game_type_gotcha.png|Game Type Gotcha]]


### Support for Board Stream for each player
A streaming URL can now be added for each player to show a `WebRTC` stream next to their score while playing. This is using [Obs.ninja](https://obs.ninja/) to handle the streaming

### Elo Changelog
New page for each player showing changes to their Elo throughout all matches played

## Changed
### Bull in 420
Added `Bull` as a final double to the `420` game type

### Updated Dependencies
Updated all frontend dependencies to their latest version.
Including [MarkoJS 5.15.5](https://markojs.com/docs/marko-5-upgrade/) and [Socket.io 4.2.0](https://socket.io/docs/v4/migrating-from-3-x-to-4-0/). This will require an update of all dependent projects like [enhancements](https://github.com/kcapp/enhancements), [bot](https://github.com/kcapp/bot), [announcer](https://github.com/kcapp/announcer), etc.

## Fixed
### Spectate page
Added `Outshot Type` and `Tic-Tac-Toe` board to Spectate page

### Database Migration Dockerfile
Fixed an issue where `MySQL`driver was not included with `goose`

### Announce correct leg on checkout
### Issue causing new-leg announcements to be played twice
### Various fixes and code improvements

_________________

# v1.2.0
## General
### New Game Type: Tic-Tac-Toe
* [Wiki](https://github.com/kcapp/frontend/wiki/Games#types)
[[/images/latest_changes/1.2.0/game_type_tic_tac_toe.png|Game Type Tic Tac Toe]]

### New Game Type: Bermuda Triangle
* [Wiki](https://github.com/kcapp/frontend/wiki/Games#types)

### New Game Type: 420
* [Wiki](https://github.com/kcapp/frontend/wiki/Games#types)

### Statistics split by office
Statistics now group by the office where the match was played, instead of the office a player belongs to. This is done to better support the concept of "global" offices, and players playing matches in multiple offices

### Global offices
Offices can now be marked as global to support a office where all players belong. Mainly done to support the concept of "Home Office", where each player plays from home instead of the normal venues

## Fixes
### Issue resetting score when changing game type
### Correctly handle frontend requests to API based on origin URL
### Various fixes and code improvements

_________________

# v1.1.0
## General

### New Game Types
Multiple new game types have been added
* Cricket
* 99 Darts At X
* Around the World
* Shanghai
* Around the Clock
* [Wiki](https://github.com/kcapp/frontend/wiki/Games#types)

### Scoring input via buttons (for scoring via phone/tablet)
[[/images/latest_changes/1.1.0/button_input.png|Button Input]]
Button input can be enabled via `Options > Enable Button Input`. On phone/tablet they will be displayed by default.
* [Wiki](https://github.com/kcapp/frontend/wiki/Scoring#buttons)

### Simplified input scoring for certain practice modes
Disabling `NumLock` allows you to insert scores using  `1`, `2`, `3` and `0`. This is useful in game types like `99 Darts At X` where only a subset of inputs are required.
Simplified input is also available when scoring with buttons
[[/images/latest_changes/1.1.0/simplified_buttons.png|Simplified Buttons]]
* [Wiki](https://github.com/kcapp/frontend/wiki/Scoring#simplified-input)

### Option to get shareable link to match
`Options > Show QR` will display a QR Code which can be used to quickly open the given match input on another device. Useful when showing scores on a larger monitor, but scoring with another device
[[/images/latest_changes/1.1.0/show_qr.png|Show QR Code]]

### Improved statistics page, including global statistics
Statistics page will now show statistics per game type, which can be filtered by each office. A new Global statistics page also exist for certain global statistics per office or for all offices
[[/images/latest_changes/1.1.0/new_statistics.gif|New Statistics]]

### New statistics page for players
Player page has a new statistics view now for each game type, showing the last games played, and a overview of all stats for the given player for a given game type
[[/images/latest_changes/1.1.0/player_statistics.gif|Player Statistics]]

### Multiple QOL fixes, cleanup and minor improvements
A lot of fixes and improvements to all part of the app

### Ported all code from pug to markojs
All old code running via `pug` has been ported to `marko.js`

### Full Docker support for DB, API & Frontend
* [Docker Hub Images](https://hub.docker.com/u/kcapp)
* [Wiki](https://github.com/kcapp/frontend/wiki/Docker)

_________________
