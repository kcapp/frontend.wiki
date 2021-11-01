# kcapp

`kcapp`started back in 2015 as a way to figure out who was the better dart player between three colleagues. After lunch there was a daily darts game, where the loosers had to buy cake (or whatever the caffeteria offered as dessert that day) for the winner.

To keep track of who owed who what, and to get some statistics of who won the most games, multiple existing dart scoring applications were tested, but none of them offered the exact statistics each player wanted to prove their skills, and (not suprisingly) none of them offered cake-tracking support, so the  `Cake App` project was started.

At first it was a `Excel` spreadsheet, but this wasn't detailed enough, and manual work quickly made it too cumbersome to use. It went through a few different iterations, until March 2017 when the [initial commit](https://github.com/thordy/cakeapp/commit/3b24455a695e5b62f56e68bea4561940799268e9) for [CakeApp](https://github.com/thordy/cakeapp) was made. Originally written in `NodeJS` and [PugJS](https://pugjs.org) with a `SQLite`database, which after more iterations eventually became `Go`, `NodeJS`, [MarkoJS](https://markojs.com/) and `MySQL`.

At one point it was also suggested to shorten the name (Web 2.0 style), and `CakeApp` became `kcapp`, pronounced [keɪk æp](https://en.wikipedia.org/wiki/Help:IPA/English), or simply. `Cake App`

Since 2015 a lot has happend, and `kcapp`has evolved from keeping track of cakes, to a [full-fledged darts scoring application](https://github.com/kcapp/frontend/wiki).

The original database, which has been around since early 2017 now has over `8000` matches played, `200+` users and almost `15 000 000` points scored
