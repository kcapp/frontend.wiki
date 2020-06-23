# Latest Changes

# v1.0.1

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
Disabling `NumLock` allows you to insert scores using  `1`, `2`, `3` and `0`. Simplified input is also available when scoring with buttons
[[/images/latest_changes/1.1.0/simplified_buttons.png|Simplified Buttons]]
* [Wiki](https://github.com/kcapp/frontend/wiki/Scoring#simplified-input)

### Option to get shareable link to match
[[/images/latest_changes/1.1.0/show_qr.png|Show QR Code]]
`Options > Show QR` will display a QR Code which can be used to quickly open the given match input on another device. Useful when showing scores on a larger monitor, but scoring with another device

### Improved statistics page, including global statistics
[[/images/latest_changes/1.1.0/new_statistics.gif|New Statistics]]
Statistics page will now show statistics per game type, which can be filtered by each office. A new Global statistics page also exist for certain global statistics per office or for all offices


### New statistics page for players


### Multiple QOL fixes, cleanup and minor improvements
A lot of fixes and improvements to all part of the app

### Ported all code from pug to markojs
All old code running via `pug` has been ported to `marko.js`

### Full Docker support for DB, API & Frontend
* [Docker Hub Images](https://hub.docker.com/u/kcapp)
* [Wiki](https://github.com/kcapp/frontend/wiki/Docker)