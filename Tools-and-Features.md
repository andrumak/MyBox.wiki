## [Tools and Features](https://github.com/Deadcows/MyBox/tree/master/Tools)
#### 

### AssetPressetPreprocessor
Tool to unleash true power of [Preset assets](https://docs.unity3d.com/Manual/Presets.html) and rid off of [AssetPostprocessor](https://docs.unity3d.com/ScriptReference/AssetPostprocessor.html) scripts. 
1. Create some Presets! :)
2. Access this tool via "Tools/MyBox/Postprocess Preset Tool" menu item.
3. First time accessed you'll see Save Folder Panel prompt to create AssetsPresetPostprocessBase asset.
4. Either use menu item again or manually select this asset to access its inspector.
5. Fill up ConditionalPresetsBase with your presets! Conditions supported: "Path contains", "FileType", "Prefix", "Postfix".

   You may reorder Conditional Preset items. First item that match all conditions will be applied.
6. Reimport existing assets. Newly imported assets will be set up accordingly.


![AssetPressetPreprocessor](https://habrastorage.org/webt/qm/vz/oh/qmvzohmqienmum3ml0xbuxrngu4.gif)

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


//TODO:
ImageStringConverter
AutoSaveFeature
CleanEmptyDirectoriesFeature
SerializedPropertyViewer
ToggleLockHotkey