### Install and Update via UPM
Easiest way is to [install MyBox as a package](https://docs.unity3d.com/Manual/upm-ui-giturl.html). <br />
1) Open UPM: "Window/Package Manager" <br />
2) Click "+" button at the top left <br />
3) Select "<b>Add package from git URL</b>" and paste following URL: <br />
```
https://github.com/Deadcows/MyBox.git
```
 <br />
To update MyBox use "Tools/MyBox/MyBox Window", "Update UPM version" button, or simply follow the steps above!


### Install via OpenUPM

The package is available on the [openupm registry](https://openupm.com). You may install it via [openupm-cli](https://github.com/openupm/openupm-cli).

```
openupm add com.domybest.mybox
```

### Enable Intellisense
To see method descriptions you need to enable .csproj generation in Unity preferences:<br />
In Unity Editor, open <i>Edit > Preferences > External Tools</i> and enable <i>"Generate .csproj files for"</i> <b>Registry packages</b> and <b>Git packages</b>, then click <i>"Regenerate project files"</i>.<br /> 
![](https://habrastorage.org/webt/l9/lu/d9/l9lud9vdudpcau6r5eali1rxcxi.png)
<br />
The next time you open your IDE, Intellisense will show you comments for MyBox's methods.


<br /><br />
...or simply put MyBox folder downloaded from git somewhere under your Assets folder 🤨<br />

### MyBox settings
In MyBox Window you can find some settings, like [Cleanup Empty Directories](https://github.com/Deadcows/MyBox/wiki/Features#cleanup-empty-directories) or [Autosave on Playmode](https://github.com/Deadcows/MyBox/wiki/Features#save-scene-on-playmode).<br>
Most options are toggled off by default, to eliminate confusion and possible performance issues.<br>
The window is located in `Tools/MyBox/MyBoxWindow`.<br>

![image](https://github.com/Deadcows/MyBox/assets/969858/2a352f23-a626-49cb-9fb5-8a9d8a43c6cf)

#### SO Processing – enable project scan for MustBeAssigned and AutoProperty to work with ScriptableObjects
By default this option is turned off, as it adds extra time before Playmode and Save to scan the Assets for SO that implement those attributes.

#### Compatibility with Odin Inspector and other libraries
MyBox will detect installed Odin Inspector and will disable **"Inspector override"** automatically. It is also will toggle off ReadOnlyAttribute and some other incompatible things. <br>
For compatibility with other libraries that rely on UnityEngine.Object custom drawer, disable the **"Inspector override"** option. <br>
It is required for [[ButtonMethod]](https://github.com/Deadcows/MyBox/wiki/Attributes#buttonmethod) and [[Foldout]](https://github.com/Deadcows/MyBox/wiki/Attributes#foldout) attributes to work though.<br>
