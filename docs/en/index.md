# Pixel Beat 'Em Up Maker

**A complete pixel-art beat 'em up and its editor, for Unity 6**

Pixel Beat 'Em Up Maker is a finished side-scrolling brawler for one or two players and the Studio to turn it into your own. Play the sample game,
tune every fight and every blow in one window, and build your own ideas on top in C#.

![A fight on the street of the sample game](assets/images/fight.png)

## What is in the package

- **Temple Road**, a complete sample game: stages with their own places, weather, dangers and bosses, a story, a shop between the stages and an ending.
- **Heroes, opponents and bosses** with combos, grabs, throws, rolls, dash attacks and special blows. See [Heroes, opponents and blows](fighters.md).
- **Weapons** to pick up, swing and throw. See [Weapons and shop](weapons-shop.md).
- **Two players on one screen** who can help each other up. See [Controls](controls.md).
- **The Studio**, one window for stages, story, fighters, weapons, shop, backdrops and settings. See [The Studio](studio.md).
- **A game of your own** in its own folder, safe from updates of the kit. See [A game of your own](your-game.md).
- **Full C# source** and a hook for your own bots, tests and statistics. See [Extending with code](extending.md).

## Start here

1. Follow the [quick start](quick-start.md) to play the sample and change your first fight.
2. Start [a game of your own](your-game.md).
3. Look up a page of [the Studio](studio.md) when you need it.

## Requirements

- Unity **6000.0** or newer. Built and played on Windows with 6000.0.47f1. The scripts also compile without errors in 6000.7.0b11.
- The **Universal Render Pipeline** with the **2D Renderer**, and the **Input System**. The **Universal 2D** project template has both. The Built-in pipeline and HDRP are not supported.
- Keyboard and gamepad. There is no online play and there are no touch controls.
