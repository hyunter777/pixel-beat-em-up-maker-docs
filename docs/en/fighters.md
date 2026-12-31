# Heroes, opponents and blows

Choose a fighter in the list. **▶ Play This Hero** plays the open stage with this hero, **▶ Fight** fights only this opponent.

![A boss on the Opponents page](assets/images/opponent.png)

## Body and behaviour

| Field | Meaning |
|---|---|
| Health, Walk speed, Run speed | Speeds are in units a second |
| Half width, Height | How large the body is for blows |
| Poise | How many blows it takes before one stops it. 0: every blow stops it |
| Voice | How high it shouts. 1: as recorded, less is deeper, 0: silent |
| Throws (heroes) | *Over the hip* is quick. *Overhead* is slow, flies further and hurts more |
| Own weapon (heroes) | Always has a weapon in hand, so none is picked up |
| Rest (opponents) | Seconds between its own attacks |
| Guard (opponents) | The chance to block a light blow from the front |
| Strikes back with, After blows | The blow with which it frees itself when it is hit again and again |
| Leaves weapon, How often | A weapon it may leave when it is beaten |
| Boss | A health bar at the bottom of the screen and a second phase at half health |

## The chain of blows

Pressing attack again and again goes through these blows from left to right. The last one is the finish. Below the chain you choose the blow **In the air**,
**While running**, **While holding** and the **Special blow**.

![A hero and the chain of blows](assets/images/chain.png)

A new blow of a hero does nothing until it is in the chain or chosen for one of these places.

## A blow

![A blow with its reach and its timing](assets/images/blow.png)

The picture shows the blow as it plays. The red box is where it hits. **Drag its red edges** to change the reach. The strip below has three parts: blue is the warning, red the
hit, grey the recovery. **Drag the borders** to change the times.

| Field | Meaning |
|---|---|
| Motion, First hit picture, Hit pictures | Which pictures are shown, and which of them hit |
| Ahead, Behind, Depth | How far the blow reaches to the front, to the back and across the street |
| Step in | Speed forward while the blow goes out |
| Damage, Push | What it takes, and how far it shoves |
| Freeze | Seconds everything stands still when it lands |
| Knocks down, Launch speed | Whether they fall, and how fast they fly sideways and up |
| Hits | How often it hits the same one while it goes on |
| Heavy blow | Cannot be blocked, shakes the screen and breaks things at once |
| Trail of light | What the blade or foot leaves behind. A trail was made for one motion and one reach, so look at it in the picture |
| Flash of a hit | What appears where the blow lands. A heavy blow takes the picture with `_big` at the end of its name, if there is one |

Blows of opponents also say **when they are used**: from and to which distance, how often, and from which phase of a boss. Their **Kind** can be:

| Kind | What it does |
|---|---|
| Normal | Strikes |
| Rush | Runs forward |
| Leap | Jumps onto the hero |
| Dive | Kicks through the hero from the air |
| Quake | Shakes the ground |
| Throw | Sends off a picture from a folder called `Props` |
| Grab | Seizes the hero and throws them |

**Goes on with** names a blow that follows by itself.

## Your own fighter

1. Press **+ New** or **Duplicate**. The file goes into `Assets/My Beat Em Up`.
2. On the card **Pictures** drop a sprite sheet, a folder or sliced sprites on a motion. For a sheet, give the size of one cell, the row, the first cell and the number of pictures.
3. Set **Pixels per unit** and **Pixels under feet** until the fighter stands on the ground.

![The motions of a fighter](assets/images/motions.png)

The fighter should look to the right. If yours looks to the left, turn on **Look to the left**.

A new fighter starts as a copy, so motions without your pictures still show the one it was copied from. When you have pictures for *Standing*, press
**Use Only My Pictures**. From then on the nearest motion of yours stands in for a missing one, and the Check page names it.
