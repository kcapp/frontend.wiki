## Game Types
There are different types of games which can be played
* X01
    * This is the classic dart game type. Each player starts with X01 points (301, 501, 701) and compete to reach zero. Starting player is determined by shooting for bull, where the closest player start (in case of a draw, rethrow). The finishing dart must be a double to finish the game. More information can be found on [Wikipedia](https://en.wikipedia.org/wiki/Darts#Games)
* X01 Handicap
    * This is the same as `X01`, but a starting handicap can be given to each player as an additional number of points that must be hit before checking out
* Cricket
    * Cricket is another popular mode of darts. The goal is to close each number from `15`-`20` and `Bull`. A number is closed once hit 3 times. Once closed continous hits on the number will give that amount of points to all other players who have not closed the given number. The game finishes when a player has closed all the number and has the lowest score. More information can be found on [Wikipedia](https://en.wikipedia.org/wiki/Cricket_(darts))
* 9 Dart Shootout
    * This type is often used as a tie breaker in tournaments. Each player starts with zero points, and shoot 9 darts (3 darts at a time) and see who can score the most points. Starting player is determined by going for bull, whoever is closest determines the starting order.
* 99 Darts at X
    * This is a practice game where each player will throw 99 darts at a given number. Points are given for each hit, with `single` counting as `1`, `double`as `2` and `triple` as `3` points. The winner is the player with the most points once everyone has thrown 99 darts at the given number.

## Game Modes
There are multiple game modes supported. Each mode determines how many games must be played to determine a winner

|            Name            | Short | Max Players | Possible Outcomes                      | Draw Possible |
|:--------------------------:|-------|-------------|----------------------------------------|---------------|
| Single Game                | Bo1   |  -          | 1-0, 0-1                               | No            |
| Best of 3 / First to Win 2 | Bo3   |  -          | 2-0, 2-1, 1-2, 0-2                     | No            |
| Best of 5 / First to Win 3 | Bo5   |  -          | 3-0, 3-1, 3-2, 2 -3, 1-3, 0-3          | No            |
| Best of 7 / First to Win 4 | Bo7   |  -          | 4-0, 4-1, 4-2, 4-3, 3-4, 2-4, 1-4, 0,4 | No            |
| Best of 2                  | Bo2   |  2          | 2-0, 1-1, 0-2                          | Yes           |
| Best of 4                  | Bo4   |  2          | 3-0, 3-1, 2-2, 1-3, 0-3                | Yes           |
