# Pictures, sounds and fonts

Everything of yours goes into `Assets/My Beat Em Up`, never into the kit's folder. The folders below are made when you [start your own game](your-game.md).

| Folder | What |
|---|---|
| `Props` | Things on the stage: breakables, props, dangers. 16 pixels are one unit |
| `Ground` | Ground pieces of 320 x 160 pixels |
| `Music` | Music for backdrops, the title, bosses and the ending |
| `Ambience` | Sounds for the air of a place |
| `Sounds` | Sound effects. One with the name of a sound of the kit takes its place |
| `Vfx` | Effects: a picture and a text file of the same name |

Press **Refresh Library** on the Settings page after you add files. New pictures there are imported sharp and without compression.

Pictures of fighters may lie anywhere in the project. You drop them on a motion, see [Your own fighter](fighters.md#your-own-fighter).

## Several takes of a sound

A sound that is heard all the time can have several takes. Put `hit_light_2` and `hit_light_3` beside `hit_light`, and they are played in turn. The numbers must
follow on: after the kit's last take comes the next number. A file called `hit_light` replaces the kit's sound and all its takes.

## Font

Everything the game writes is in one font, chosen on the Settings page. Any `.ttf` or `.otf` file will do, also one with the letters of another language. The sizes fit themselves to the
height of the font's capitals. The Check page names letters the font does not have.

## Words

The title, all names, the story, the help and the ending are changed in the Studio. The words of the menus, such as OPTIONS or STAGE CLEAR, are in the C# files
in `Assets/PixelBeatEmUp/Runtime`, most of them in `Menu.cs`. An update of the kit writes over these files, so note down what you changed.

## Effects

An effect is a picture with all its frames and a `.json` file of the same name beside it. Names that begin with `tr_` can be chosen as a trail, names that begin with `fx_` as a flash.

```json
{ "originX": 46, "originY": 38, "frames": [ { "x": 0, "y": 0, "w": 92, "h": 76 }, { "x": 92, "y": 0, "w": 92, "h": 76 } ] }
```

`x` and `y` are the upper left corner of a frame in the picture, in pixels. `originX` and `originY` are the point inside a frame that is put on the fighter's feet (a trail) or on the place
that was hit (a flash). A trail shows 30 frames a second and is made for a fighter who looks to the right.
