# A game of your own

Start your own game before you change things. The kit's files are written over when you update the kit. Yours are not.

## Start

On the **Settings** page of the Studio press one of these:

- **Start With the Samples:** a copy of the sample game to change bit by bit.
- **Start Empty:** a game with one new stage, no shop and no ending. The sample fighters stay at hand.

Your game's settings and its scene then lie in `Assets/My Beat Em Up`, and the Studio works on them from then on. You may rename or move these files. The Studio finds them again.

![The Settings page with your game at the top](assets/images/settings.png)

## Copy what you want to change

You can use the kit's stages, fighters, weapons, backdrops and shop in your game as they are. Before you change one, press **Duplicate**. The page tells you when
something is part of the kit, and shows the badge **Yours** when it is your own.

| Copy of | What happens |
|---|---|
| A stage | It takes the original's place in your game |
| The shop | Your game uses the copy at once |
| A fighter, weapon or backdrop | Choose it in the stages that shall use it |

## Leave a sample out

- Turn off **Can be chosen** for a hero, or **In the trials** for an opponent.
- Take stages out of the list on the Settings page. Their files stay.
- Turn off **Trials** on the Settings page, and both trials are gone from the title screen.

## After an update of the kit

Open the Studio once. Your game then takes in the kit's new pictures and sounds. Changes you made to the kit's own C# files are lost in an update, so keep your
code in [scripts of your own](extending.md).
