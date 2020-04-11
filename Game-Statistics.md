# Game Statistics
![bitmoji](https://sdk.bitmoji.com/render/panel/e09b6e67-e890-4746-9111-0f4c2de77dec-25963274-2f66-4e42-b8ab-903257415e7b-v1.png?transparent=1&palette=1&width=246)

## Definition
The game statistics defines which values should be stored for each game.
This is specified in GameType, where the enumeration takes the parameter Class<? Extends GameStatistics>.

## Default Game Statistics
The default game statistics contain games played, games won, and time played for each game.
If you want more information than this, you must use custom game statistics.

## Custom Game Statistics
You can create a custom games statistic model by extending GameStatistics.

**Important: You must declare an empty public constructor in this class.** This is because the API uses reflection to initiate this class for storing and reading JSON data. You must also declare a constructor which initialises all necessary fields. All fields should stay public for convenience. An example of this can be found in the games.meta.statistics package.
 
You must implement the method getInventory(). In this method, you must return the presentation of the statistics in the GUI. **You must return a MonkyItemStack array of size 54.** It is also important to note that slots 0, 4, and 8 are taken up by default GUI items.
