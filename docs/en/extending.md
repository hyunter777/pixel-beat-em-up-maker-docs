# Extending with code

Everything is C# source in the namespace `FlyCat.BeatEmUp`. Your scripts can use it from any folder. If your scripts have an assembly definition of their own, add a reference to
`FlyCat.BeatEmUp`, and to `FlyCat.BeatEmUp.Editor` for editor scripts.

Keep your code in files of your own outside `Assets/PixelBeatEmUp`. Then an update of the kit does not touch it.

## How the game is built

- **`World`** runs the game. It is one component in the scene and makes everything else when the scene starts.
- **`Fighter`** is everyone who fights. **`Hero`** and **`Foe`** add what only heroes and only opponents do.
- **`FighterData`, `StageData`, `WeaponData`, `BackdropData`, `ShopData`** and **`KitLibrary`** are ScriptableObjects. They hold what you set in the Studio.
- **`Watcher`** is told what happens in a fight and can play the game itself.

All members used below are listed on [Scripting reference](api.md). All examples were compiled and run with the package.

## Get hold of the world

```csharp
World world = FindAnyObjectByType<World>();
```

Do this in `Start` or later, in the scene that holds the game. The heroes and opponents are there once the game has started, so check `world.mode` before you use them.

## Send in opponents

Put this on an object in your game's scene and choose an opponent in the Inspector.

```csharp
using FlyCat.BeatEmUp;
using UnityEngine;

/// Sends one more opponent from the right every few seconds of play.
public class Ambush : MonoBehaviour
{
    public FighterData who;
    public float every = 15;
    World world;
    float next;

    void Start()
    {
        world = FindAnyObjectByType<World>();
        next = every;
    }

    void Update()
    {
        if (!world || !who || world.mode != World.Mode.Play) return;
        if (world.playTime < next - every) next = every;   // the stage has begun anew
        if (world.playTime < next) return;
        next += every;
        Foe foe = world.Send(who, 1, Lane.Any);            // null when the street is full
        if (foe) world.Shake(.15f);
    }
}
```

## Drop money and weapons

```csharp
using FlyCat.BeatEmUp;
using UnityEngine;

/// Every few beaten opponents, money and a weapon fall beside the hero.
public class BonusDrop : MonoBehaviour
{
    public int afterEvery = 10, money = 200;
    public WeaponData weapon;
    World world;
    int paid;

    void Start() => world = FindAnyObjectByType<World>();

    void Update()
    {
        if (!world || world.mode != World.Mode.Play) return;
        if (world.beaten < paid) paid = 0;                 // the stage has begun anew
        if (world.beaten < paid + afterEvery) return;
        paid += afterEvery;
        Fighter hero = world.heroes[0];
        world.DropMoney(money, hero.x + 2, hero.z);
        if (weapon) world.DropWeapon(weapon, hero.x + 3, hero.z, weapon.uses);
        world.Stop(.1f);
    }
}
```

## Start a stage from your own code

```csharp
using FlyCat.BeatEmUp;
using UnityEngine;
using UnityEngine.InputSystem;

/// F1 starts the first stage at once, F2 the second.
public class StageKeys : MonoBehaviour
{
    World world;

    void Start() => world = FindAnyObjectByType<World>();

    void Update()
    {
        if (Keyboard.current == null) return;
        if (Keyboard.current.f1Key.wasPressedThisFrame) Go(0);
        if (Keyboard.current.f2Key.wasPressedThisFrame) Go(1);
    }

    public void Go(int number)
    {
        if (world && number < world.kit.stages.Length) world.StartGame(world.kit.stages[number], 1);
    }
}
```

## Listen to a fight

A `Watcher` is told about every blow, grab and loss of health. Give `Watcher.Make` a function before the scene starts, and the game asks it for a watcher. There is one watcher at a time.

```csharp
using FlyCat.BeatEmUp;
using UnityEngine;

/// Counts blows, grabs and damage while somebody plays, and writes them to the Console at the end.
public class FightLog : Watcher
{
    int blows, grabs;
    float given, taken;

    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
    static void SignUp() => Make = world => new FightLog();

    FightLog() => live = true;   // real keys and gamepads keep working

    public override void Contact(Fighter by, Fighter other, Strike blow, float apart, bool hit)
    {
        if (hit && by.IsHero) blows++;
    }

    public override void Grabbed(bool somebody)
    {
        if (somebody) grabs++;
    }

    public override void Dealt(Fighter to, Fighter by, float damage)
    {
        if (to.IsHero) taken += damage;
        else given += damage;
    }

    public override void Close() =>
        Debug.Log($"Blows {blows}, grabs {grabs}, damage given {given:0}, damage taken {taken:0}");
}
```

!!! note
    Set `live` to true when a person plays. Without it the menus and the pause key do not answer, because the game expects your code to play.

## Let the computer play

A watcher can fill the pads. That is enough for a bot, a demo or an automatic test.

```csharp
using System.Linq;
using FlyCat.BeatEmUp;
using UnityEngine;

/// Plays by itself: walks to the nearest opponent and strikes.
public class WalkingBot : Watcher
{
    readonly World world;
    int frame;

    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
    static void SignUp() => Make = world => new WalkingBot(world);

    WalkingBot(World w)
    {
        world = w;
        skipTitle = true;
        fast = true;    // every picture is one step of the game...
        speed = 4;      // ...times four
    }

    // a save file of its own, so that a test never changes the player's
    public override string SaveFolder => Application.temporaryCachePath;

    public override void Think()
    {
        PadState pad = world.pads[0];
        pad.auto = true;             // no keyboard and no gamepad for this player
        pad.Clear();
        frame++;
        Fighter me = world.heroes[0];
        Fighter near = world.foes.Where(f => f.st != St.Gone && !f.Dead)
            .OrderBy(f => Mathf.Abs(f.x - me.x)).FirstOrDefault();
        if (!near)
        {
            pad.x = 1;               // nobody here: walk on
            pad.attack = frame % 40 == 0;   // passes over what is said, and breaks what stands in the way
            return;
        }
        float dx = near.x - me.x, dz = near.z - me.z;
        if (Mathf.Abs(dx) > 1.6f) pad.x = Mathf.Sign(dx);
        if (Mathf.Abs(dz) > .3f) pad.z = Mathf.Sign(dz);
        if (Mathf.Abs(dx) < 2.4f && frame % 6 == 0) pad.attack = true;
    }
}
```

`fast` makes every picture one step of the game, however long it really took. `speed` makes several steps for each picture. Opponents use Unity's `Random`, so two runs differ unless you
set the same seed with `Random.InitState`.

## Read and change the data

The ScriptableObjects can be read and changed from editor scripts. This one adds two menu items for the opponents of your own game:

```csharp
using System.Linq;
using FlyCat.BeatEmUp;
using UnityEditor;
using UnityEngine;

/// Two menu items for a game of your own. Put this file into a folder called Editor.
public static class OpponentTable
{
    static FighterData[] Mine => AssetDatabase.FindAssets("t:FighterData", new[] { "Assets/My Beat Em Up" })
        .Select(AssetDatabase.GUIDToAssetPath).Select(AssetDatabase.LoadAssetAtPath<FighterData>)
        .Where(f => !f.hero).ToArray();

    [MenuItem("Tools/My Game/List My Opponents")]
    public static void List()
    {
        foreach (var f in Mine) Debug.Log($"{f.title}: health {f.hp}, {f.strikes.Length} blows, strongest {f.strikes.Max(s => s.damage)}");
    }

    [MenuItem("Tools/My Game/10 Percent More Health")]
    public static void MoreHealth()
    {
        var all = Mine;
        Undo.RecordObjects(all, "More health");
        foreach (var f in all)
        {
            f.hp = Mathf.Round(f.hp * 1.1f);
            EditorUtility.SetDirty(f);
        }
        AssetDatabase.SaveAssets();
    }
}
```

!!! warning
    A ScriptableObject that is changed by code while the game plays in the editor **stays changed** after you stop. Set the value back yourself, or change the fighter in the world instead,
    such as `foe.hp`.
