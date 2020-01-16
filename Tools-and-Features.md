### [Sources](https://github.com/Deadcows/MyBox/tree/master/Tools)
**[AssetPressetPreprocessor](https://github.com/Deadcows/MyBox/wiki/Tools-and-Features#assetpressetpreprocessor)** — Conditionally apply Presets to your assets on import<br />
**[TimeTest](https://github.com/Deadcows/MyBox/wiki/Tools-and-Features#timetest)** — Measure performance with simple api<br />
**[IPrepare](https://github.com/Deadcows/MyBox/wiki/Tools-and-Features#iprepare)** — Easy way to replace caching, calculations and asserts from playmode<br />
**[Features](https://github.com/Deadcows/MyBox/wiki/Tools-and-Features#cleanup-empty-directories-and-autosave-features-and-some-hotkeys)** — Cleanup Empty Directories, AutoSave featur, Hotkeys<br />
**[UnityEvent Inspector](https://github.com/Deadcows/MyBox/wiki/Tools-and-Features#reworked-unityevent-inspector)** — Allows you to fold and reorder event subscribers<br />

--------

### AssetPressetPreprocessor
Tool to unleash true power of [Preset assets](https://docs.unity3d.com/Manual/Presets.html) and rid off of [AssetPostprocessor](https://docs.unity3d.com/ScriptReference/AssetPostprocessor.html) scripts. 
1. Create some Presets! :wink:
2. Access this tool via "Tools/MyBox/Postprocess Preset Tool" menu item.
3. First time accessed you'll see Save Folder Panel prompt to create AssetsPresetPostprocessBase asset.
4. Either use menu item again or manually select this asset to access its inspector.
5. Fill up ConditionalPresetsBase with your presets! Conditions supported: "Path contains", "FileType", "Prefix", "Postfix".

   You may reorder Conditional Preset items. First item that match all conditions will be applied.
6. Reimport existing assets. Newly imported assets will be set up accordingly.


![AssetPressetPreprocessor](https://habrastorage.org/webt/qm/vz/oh/qmvzohmqienmum3ml0xbuxrngu4.gif)
![AssetPressetPreprocessor2](https://habrastorage.org/webt/v0/yc/pz/v0ycpznhbu2lmxxa3tunpwjggc8.png)

_note that Presets will apply **all** import settings and sometimes you'll don't want that. For example, you probably will want to keep SpriteBorder setting of your sprites. You able to exclude such properties through ConditionalPresetsBase inspector. SpriteBorder excluded by default. Push "Apply Excludes" button to update existing ConditionalPresets._

_Please contact me if you'll find out some other properties that should be excluded by default_

------

## TimeTest 
TimeTest is a tool to benchmark code with simple api
```c#
// Use static methods
TimeTest.Start(string title, bool useMilliseconds = false)
...
TimeTest.End()
// Or as disposable with using statement
using (new TimeTest(string title, bool useMilliseconds = false))
{
  ...
}
```

Example:
```c#
TimeTest.Start("1k GO creation", true);
		
List<GameObject> objects = new List<GameObject>();
for (var i = 0; i < 1000; i++)
{
  objects.Add(new GameObject("Object No" + i));
}

TimeTest.End();

using (new TimeTest("Massive parenting"))
{
  Transform parent = null;
  foreach (var o in objects)
  {
    if (parent == null)
    {
      parent = o.transform;
      continue;
    }
    o.transform.SetParent(parent);
    parent = o.transform;
  }
}
```
![TimeTest Example][TimeTest]

[TimeTest]: http://deadcow.ru/MyBox/TimeTest.png "TimeTest Example"

------

## Cleanup Empty Directories and AutoSave features and some Hotkeys

**Cleanup** feature will remove empty folders on save. No more pesky .meta files for empty folders in your vcs :raised_hands:

**AutoSave** will save your scenes on Playmode. You'll be glad it's on, especially if Unity will crash a few times in a row

**Toggle Inspector Lock** hotkey [Alt+Q] is with me for years. I don't know how I'd survive without it. It is SOOO EXHAUSTING to toggle inspector lock manually :weary:

Both features located in "Tools/MyBox/" menu and may be disabled (enabled by default)

![Features](https://habrastorage.org/webt/i7/v-/fx/i7v-fx8faf8knyeu9mjniczjasm.gif)

------

## IPrepare

#### _tldr; bool Prepare() is called on MonoBehaviours every time you enter playmode and marks component dirty + saves the scene if method returns true;_


IPrepare is a way to cache some things and perform calculations on Edit time, not Play time.<br />
I was inspired to make this one by [Playdead (creators of Limbo and Inside) 2016 talk](https://youtu.be/mQ2KTRn4BMI?t=696).
They are using [PostProcessScene](https://docs.unity3d.com/ScriptReference/Callbacks.PostProcessSceneAttribute.html) to cache things on build time. I was eager to bring this idea to my projects but soon realised that it's handy to use freshly cached result on playmode right away. <br />
To achieve this you may simply implement IPrepare on MonoBehaviour and every time you hit play Prepare() will be called automatically and changes (if any) will be saved to the scene <br />

For instance, you want to find all Waypoints on scene and assign to your NPCs:
```c#
// Some relatively heavy calculation
this.Waypoints = FindObjectsOfType<Waypoint>().Where(w => w.Agent.Name => this.Name).ToArray();
```
Surely you may put this in Awake, but if you are interested fast execution you'd like to put as much calculations as possible away from play time. The only thing you need to do now is to implement IPrepare.<br />

You'll notice, that Prepare() method returns bool. This is because we need to know that something changed, otherwise we will save our scene every time we hit play. This check will require some little bit of extra work, but it totally worth it! Besides, MyBox provides several extension methods that'll help you with that:

```c#
public bool Prepare() 
{
// Conditional compilation is not required. 
// No need to keep this code in build either :)
#if UNITY_EDITOR 
  var waypoints = FindObjectsOfType<Waypoint>().Where(w => w.Agent.Name => this.Name).ToArray();
  // It's nice place to keep your checks/assertions too
  if (waypoints.IsNullOrEmpty()) Debug.LogWarning("No waypoints found for agent " + this.Name, this);
  // ContentsMatch is extension method for collections. Part of MyCollections.cs
  if (!waypoints.ContentsMatch(this.Waypoints)) 
  { 
    _behaviors = behaviors;
    return true;
  }
#endif
  return false;
}
```


------

## Reworked UnityEvent inspector

Nice-looking UnityEvent inspector, allows to fold and reorder your event subscribers:

![](https://user-images.githubusercontent.com/6024487/34806676-697fdfb4-f652-11e7-883e-d8c6fdcd826c.gif)

_thanks to [Byron Mayne](https://gist.github.com/ByronMayne/70a46e73f3af7fb9fec7437174dd4858) for sharing_


------

//TODO:
ImageStringConverter

SerializedPropertyViewer