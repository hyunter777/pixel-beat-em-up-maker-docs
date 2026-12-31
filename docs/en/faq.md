# FAQ and troubleshooting

## The keys do nothing

Set **Edit > Project Settings > Player > Active Input Handling** to **Input System Package** or **Both**, and click into the Game view once. If you wrote a [Watcher](extending.md#listen-to-a-fight), set its `live` to true.

## Everything is pink or not to be seen

The project does not use the Universal Render Pipeline with the 2D Renderer. Make a pipeline asset with **Create > Rendering > URP Asset (with 2D Renderer)** and choose it in **Project Settings > Graphics** and **Quality**.

## Pixels look uneven

Choose a multiple of 384 x 216 in the Game view, such as 768 x 432 or 1920 x 1080, and set the scale of the view to 1x if you can.

## "The kit library is missing"

Press **Make the library** in the Studio. If the message comes back, import the whole package again. The folder has to be `Assets/PixelBeatEmUp`.

## My picture is not in the list

Put it into the right folder of `Assets/My Beat Em Up`, see [Pictures, sounds and fonts](look-and-sound.md), and press **Refresh Library** on the Settings page.

## My fighter floats or sinks into the ground

Set **Pixels under feet** to the number of empty pixels below the feet in your pictures.

## My fighter walks backwards

Its pictures look to the left. Turn on **Look to the left** on the card Pictures.

## My new blow is never used

A blow of a hero has to be in the chain, or be chosen for the air, the run, the hold or the special. A blow of an opponent needs **Often** above 0 and a distance at which it is used.

## My copy is not in the game

A copied stage takes the original's place. A copied fighter, weapon or backdrop has to be chosen in the stages that shall use it.

## Some letters are missing

The font does not have them. The Check page names them. Choose another font on the Settings page.

## My changes are gone after an update

They were made in files of the kit. Press **Duplicate** before you change something, and keep your scripts outside `Assets/PixelBeatEmUp`.

## How do I begin again without a save?

Close the game and delete `save.json` in the folder `Application.persistentDataPath`. Unity's manual tells where this folder is on each system.
