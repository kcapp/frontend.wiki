## Types
There are multiple types of games which can be played
* X01
    * This is the classic dart game type. Each player starts with X01 points (301, 501, 701) and compete to reach zero. Starting player is determined by shooting for bull, where the closest player start (in case of a draw, rethrow). The finishing dart must be a double to finish the game. More information can be found on [Wikipedia](https://en.wikipedia.org/wiki/Darts#Games)
* X01 Handicap
    * This is the same as `X01`, but a starting handicap can be given to each player as an additional number of points that must be hit before checking out
* Cricket
    * Cricket is another popular mode of darts. The goal is to "close" each number from `15`-`20` and `Bull`. A number is closed once hit 3 times. Once closed continous hits on the number will give that amount of points to all other players who have not closed the given number. The game finishes when a player has closed all the number and has the lowest score. More information can be found on [Wikipedia](https://en.wikipedia.org/wiki/Cricket_(darts))
* 9 Dart Shootout
    * This type is often used as a tie breaker in tournaments. Each player starts with zero points, and throws 9 darts (3 darts at a time) and see who can score the most points. Starting player is determined by going for bull, whoever is closest determines the starting order.
* 99 Darts at X
    * Practice game where each player will throw 99 darts at a given number. Points are given for each hit, with `single` counting as `1`, `double`as `2` and `triple` as `3` points. The winner is the player with the most points once everyone has thrown 99 darts at the given number.
* Around the World
    * Practice game consisting of 21 rounds. For each round the goal is to hit the corresponding target number as many times as possible. Points are scored for `single`, `double `and `triple`, so the maximum score per round is `3 x triple`. The winner is the player with the most points after 21 rounds
* Shanghai
    * This is exactly the same as Around The World, except it adds another win condition. If a player is able to hit a `single`, `double` and `triple` of the current target number for a round, that player automatically wins the game, no matter the score of other players. More information can be found on [Wikipedia](https://en.wikipedia.org/wiki/Darts#Shanghai)
* Around the Clock
    * Practice game where the goal is to hit each number from `1` to `20` and finally `Bull` in the fewest darts possible. Each player starts with `0 points` and get `1 point` for each target hit. Winner is the player who first hits `Bullseye`. Only singles count, except for bull where both single and double is valid. More information can be found on [Wikipedia](https://en.wikipedia.org/wiki/Darts#Round_the_Clock)
* Tic-Tac-Toe
    * This game will create a tic-tac-toe board, with numbers based on the starting score selected when starting the game. The goal of the game is to get three numbers in a row, vertically, horizontally or diagonally. Each player will alternate turns throwing three darts trying to hit the score required. Game will end with either one player winning, or in a draw.
    * If a given number is reached before throwing three darts, a player can chose to end their visit early, and close the given number
    * When starting a game you can also specify the [Outshot](#Outshots) required to close a number
* Bermuda Triangle
    * This game consists of 13 rounds, each consisting of a specific target to hit. Players will score based on what they hit, but if no target is hit during a given round, their score will be cut in half. The rounds are as follows

    |Round|Target|
    |:---:|:----:|
    |1|Any 12|
    |2|Any 13|
    |3|Any 14|
    |4|Any Double|
    |5|Any 15|
    |6|Any 16|
    |7|Any 17|
    |8|Any Triple|
    |9|Any 18|
    |10|Any 19|
    |11|Any 20|
    |12|Any Bull (both score 25)
    |13|Double Bull|
* 420
    * Practice game where players take turns throwing three darts moving around the dart board clockwise starting with `D1`. Players start with a score of `420`, and for each hit on a double that amount of points is subtracted from their score. Winner is the player with the lowest score after 3 attempts on each double, including Bull.
* Kill Bull
    * Goal of this game is to take out the starting score with only the `bullseye` (`single` or `double`). If during a single visit a player does not hit any bullseye, the score is reset back to the starting score. Winner is first player to reach `0`
* Gotcha
    * Best played with multiple players of around the same skill level
    * Each player start at `0`, and throw three darts each, first to hit the given target score, single out. If during a visit a player gets to the same score as any other player, their score is reset back to `0`. Going above the target score will bust the player, as in `x01`

## Modes
There are multiple modes supported. Each mode determines how many games must be played to determine a winner

|            Name            | Short | Max Players | Possible Outcomes                      | Draw Possible |
|:--------------------------:|-------|-------------|----------------------------------------|---------------|
| Single Game                | Bo1   |  -          | 1-0, 0-1                               | No            |
| First to Win 2             | Bo3   |  -          | 2-0, 2-1, 1-2, 0-2                     | No            |
| First to Win 3             | Bo5   |  -          | 3-0, 3-1, 3-2, 2 -3, 1-3, 0-3          | No            |
| First to Win 4             | Bo7   |  -          | 4-0, 4-1, 4-2, 4-3, 3-4, 2-4, 1-4, 0,4 | No            |
| Best of 2                  | Bo2   |  2          | 2-0, 1-1, 0-2                          | Yes           |
| Best of 4                  | Bo4   |  2          | 3-0, 3-1, 2-2, 1-3, 0-3                | Yes           |


## Outshots
Certain game types allow different `outshots`to be selected when starting a game. This means to win a game or close certain numbers, a specific `multiplier` must be hit with the last dart

|  Name      | Short | Description                           |
|:----------:|:-----:|---------------------------------------|
| Double Out | DO    | Must finish on a `Double`             |
| Master Out | MO    | Must finish on a `Double` or `Triple` |
| Any Out    | AO    | Can finish on any multiplier          |

