### [Sources](https://github.com/Deadcows/MyBox/tree/master/Types)
**[ActivateOnStart Component](https://github.com/Deadcows/MyBox/wiki/Types#activestateonstart-component)** — Set state of specific GO on game start<br />
**[AnimationStateReference](https://github.com/Deadcows/MyBox/wiki/Types#animationstatereference)** — Specify AnimationClip on object with Animator<br />
**[AssetPath and AssetFolderPath](https://github.com/Deadcows/MyBox/wiki/Types#assetpath-and-assetfolderpath)** — Inspector button to browse for folder or asset under Assets folder<br />
**[Billboard Component](https://github.com/Deadcows/MyBox/wiki/Types#billboard-component)** — Force object to always face camera<br />
**[ColliderGizmo Component](https://github.com/Deadcows/MyBox/wiki/Types#collidergizmo-component)** — Highlight colliders and triggers in SceneView<br />
**[ColliderToMesh Component](https://github.com/Deadcows/MyBox/wiki/Types#collidertomesh)** — Generate Mesh from PolygonCollider2D data on the fly<br />
**[Commentary Component](https://github.com/Deadcows/MyBox/wiki/Types#commentary-component)** — Add text commentary to your GameObjects<br />
**[CoroutineGroup](https://github.com/Deadcows/MyBox/wiki/Types#coroutine-group)** — Wraps up bunch of coroutines to know when they all is completed<br />
**[FPSCounter Component](https://github.com/Deadcows/MyBox/wiki/Types#fpscounter)** — Display FPS counter on Playmode<br />
**[Guid Component](https://github.com/Deadcows/MyBox/wiki/Types#guidcomponent)** — Generate unique and persistent IDs<br />
**[MinMaxInt and MinMaxFloat](https://github.com/Deadcows/MyBox/wiki/Types#minmaxint-and-minmaxfloat)** — Asserts that Max => Min with handy inspector drawer<br />
**[MyCursor](https://github.com/Deadcows/MyBox/wiki/Types#mycursor)** — Nice way to set cursor with hotspot<br />
**[MyDictionary](https://github.com/Deadcows/MyBox/wiki/Types#mydictionary)** — Serializable Dictionary<br />
**[PlayerPrefs and EditorPrefs wrappers](https://github.com/Deadcows/MyBox/wiki/Types#playerprefs-and-editorprefs-wrappers)** — Save data locally with ease<br />
**[Optional and OptionalMinMax](https://github.com/Deadcows/MyBox/wiki/Types#optional-and-optionalminmax)** — Optionally assignable values<br />
**[Reorderable Collections](https://github.com/Deadcows/MyBox/wiki/Types#reorderable-collections)** — Reorder your collections in inspector<br />
**[SceneReference Component](https://github.com/Deadcows/MyBox/wiki/Types#scenereference)** — Reference scene with Scene asset in inspector<br />
**[Singleton](https://github.com/Deadcows/MyBox/wiki/Types#singleton)** — Cache and access instance of MonoBehaviour<br />
**[TransformData](https://github.com/Deadcows/MyBox/wiki/Types#transformdata)** — Type to store and apply position, rotation and scale <br />
**[UIFollow Component](https://github.com/Deadcows/MyBox/wiki/Types#uifollow-component)** — RectTransform will follow specified Transform<br />
**[UIImageBasedButton Component](https://github.com/Deadcows/MyBox/wiki/Types#uiimagebasedbutton-component)** — Used to create toggle button behaviour<br />
**[UIRelativePosition Component](https://github.com/Deadcows/MyBox/wiki/Types#uirelativeposition-component)** — Position one RectTransform relatively to another, regardless of hierarchy<br />
**[UISizeBy Component](https://github.com/Deadcows/MyBox/wiki/Types#uisizeby-component)** — Size one RectTransform relatively to another<br />


------

### ActiveStateOnStart Component
Toggles object active state on game start.<br />
For instance, I use it with UI objects, to hide in editor and automatically show in playmode.

![](https://habrastorage.org/webt/rg/br/cz/rgbrczhjyut_umb8exzueemgrsi.png)

------

### AnimationStateReference
Use to specify some AnimationClip on assigned Animator. <br />
Will automatically use Animator of current object, if any.<br />

```
public AnimationStateReference JumpState;

private void Update()
{
	if (Input.GetKeyDown(KeyCode.Space)) JumpState.Play();
}
```

![](https://habrastorage.org/webt/l_/r5/an/l_r5an_3-qljy-_qeschhue2uey.gif)

------

### AssetPath and AssetFolderPath
String wrapper to display "Browse" button in inspector.<br />
Allows to browse for folder or file path under Assets folder.<br />

	public AssetPath RequiredAsset;
	public AssetPath MainScenePath = AssetPath.WithExtension("unity");
	[Separator]
	public AssetFolderPath GameplayTestsFolder;

![](https://habrastorage.org/webt/xi/qg/mv/xiqgmvgkjba9y3hehoouky5gjh4.png)

------
### Billboard Component
Object with this component will always face camera

![](https://habrastorage.org/webt/cp/_f/wt/cp_fwtlr_7lktiihp4zci5x43tu.png)

------

### ColliderGizmo Component
Visualize colliders on scene</br>
Works with Mesh, Box, Sphere, Edge, Box2d, Circle2d, Edge2d Colliders. </br>

Also supports NavMeshObstacles!

![](https://habrastorage.org/webt/cy/7s/sm/cy7ssmqscqefqnydmdtwmitqutk.gif)

------

### ColliderToMesh
This component allows to generate Mesh from PolygonCollider2D data <br />
Edit PolygonCollider shape and use FillShape button, or generate mesh at runtime with FillShape() method <br />


![](https://habrastorage.org/webt/ex/td/u3/extdu3rn_fgfoixox3-nhyo6_i8.png)

This type was used to create foregrounds in The Final Station game 🙂

![](https://habrastorage.org/webt/ys/zc/nk/yszcnkbwmcuenx0occkem6zejqi.gif)

------

### Commentary Component 

You may add several comments with one component.<br />
To enter edit mode just click on any existing commentary<br />

![](https://habrastorage.org/webt/hw/zf/go/hwzfgot_lti11r7cfvsvww_rity.gif)

------

### Coroutine Group

Wraps up bunch of coroutines to know when they all is completed.

	// Use current MonoBehaviour to create Coroutines
	var group = new CoroutineGroup(this);

	// Or start Coroutines without MonoBehaviours
	var group = MyCoroutines.CreateGroup();

	// Add Coroutines to group
	group.StartCoroutine(...);
	// Check how many is currently executing
	group.ActiveCoroutinesAmount
	// Or with
	group.AnyProcessing


------

### FPSCounter
Add this to any object on scene to draw FPS counter in playmode.<br /> 
Allows to specify ui position and target framerate. Target Framerate is used to indicate current performance with color.

![](https://habrastorage.org/webt/xm/4-/zy/xm4-zydcysok55n8w-js3g_cwau.png)

--------

### Guid Component
Generates unique id no matter what (i.e. handles object duplication or prefab instances etc).<br />
The most viable way to create Save Game System.

![](https://habrastorage.org/webt/hf/o9/vc/hfo9vcbyso2n-9rkiizrpsffl5a.png)

------

### MinMaxInt and MinMaxFloat

`public MinMaxInt Damage;`<br />

![](https://habrastorage.org/webt/ge/p0/he/gep0headhzr5g6xjdr9fkfporsq.gif)

------

### MyCursor

```
public MyCursor Regular;
public MyCursor Interact;
...
Interact.ApplyAsConfinedCursor();
Interact.ApplyAsLockedCursor();
Interact.ApplyAsFreeCursor();
```

![](https://habrastorage.org/webt/iw/px/fr/iwpxfrrjcpkmokezqyj2viy_zto.gif)

------

### MyDictionary
For now MyDictionary is not for inspector usage, but rather for caching.<br />
I use it to preserve data in editor scripts on assembly reload.<br />
`
[Serializable]
public class AgentAgeDictionary : MyDictionary<Agent, int> {}
`

------

### Optional and OptionalMinMax
You may use predefined Optional types like OptionalFloat, OptionalString or OptionalComponent etc.<br />
Or create your own with one line of code: <br />
`[Serializable] public class OptionalRigidBody : Optional<RigidBody> { }`<br />

Some predefined Optional Types have static WithValue(T value) method to set default values from code:<br />
`public OptionalKeyCode ResetGameKey = OptionalKeyCode.WithValue(KeyCode.P);`

OptionalMinMax, well, is for optionally set min and max float values

![](https://habrastorage.org/webt/nn/kx/ve/nnkxvexvnho1autfxgnbt25xwii.gif)

------

### PlayerPrefs and EditorPrefs wrappers
You can use PlayerPrefsBool/Float/Int/String/Vector/VectorInt<br>
In Editor – EditorPrefsBool/Float/Int/String/Vector3

It is possible to assign Prefs Key in declaration or in a constructor<br>
Also, you may set the default value

```
// To assign Prefs Key in declaration use "WithKey" method:
public static readonly EditorPrefsBool SteamEnabledInEditor = EditorPrefsBool.WithKey("EditorSteamEnabled");
...
SteamEnabledInEditor.Value = !SteamEnabledInEditor.Value;
```

```
private PlayerPrefsVector2Int ScreenResolutionPref;

void Awake() {
    ScreenResolutionPref = 
        new PlayerPrefsVector2Int("Settings_ScreenResolution", new Vector2Int(Screen.width, Screen.height));
}
...
ScreenResolutionPref.Value = new Vector2Int(Screen.width, Screen.height);
```

------


### Reorderable Collections
Reorderable and ReorderableList base types allow you to create reorderable collections.<br />
Create your own with one line of code: <br />

`[Serializable] public class ReorderableNavMeshAgent : Reorderable<NavMeshAgent> { }`<br />

![](https://habrastorage.org/webt/k2/hj/vm/k2hjvmkgkrhb7dfrb8nr73vzvqu.gif)

------

### SceneReference 
Allows to refer to Scene asset in inspector and access scene via SceneName or SceneIndex.

![](https://habrastorage.org/webt/6i/ys/qp/6iysqpudyt-rycr_64r_3h4hkv0.gif)

------

### Singleton

To access MonoBehaviour on scene simply use `Singleton<MySingleMB>.Instance`. <br />
This way Instance will be cached on first access <br />

	private void Update()
	{
		// Instance will be cached on first call
		var position = Singleton<PlayerView>.Instance.transform.position;
	}

Another way to use Singleton<T> is to make it a base class for your MonoBehaviour: <br />

	public class PlayerView : Singleton<PlayerView> 
	{
		private void Awake()
		{
			// Manually call this function to cache instance and mark it with DontDestroyOnLoad()
			// Optionally, pass "false" to this method to disable DontDestroyOnLoad()
			// Also on this step all duplicating instances will be destroyed
			InitializeSingleton();
		}
	}

	// Now you also may access Instance like this
	var position = PlayerView.Instance.transform.position;

------

### TransformData

Allows to "Bake" current transform data and Restore it via inspector <br />
Also comes with **Save(transform)** and **Apply(transform)** methods and with **OnSaved** and **OnApplied** events

	public TransformData StartGamePosition;
	public TransformData WakeUpPosition;
	...
	WakeUpPosition.Apply(transform);

![](https://habrastorage.org/webt/0r/oe/zk/0roezkz4wv-kv_avq4rjsgfpv2m.gif)

------

### UIFollow Component

Used on object with RectTransform to follow Transform on the scene<br />
Set ToFollow and add desired Offset. <br />
GameCamera will be filled automatically (fill it if you use several cameras).
This fields also accessible at runtime via code<br />

![](https://habrastorage.org/webt/fr/qu/ie/frquie2_yckpiargpterwyydkga.png)

------

### UIImageBasedButton Component

Used with Button and Image components to create toggle button <br />
Comes with **OnToggled<bool>** event (first button click is "true", second is "false")<br />

![](https://habrastorage.org/webt/kl/gn/vm/klgnvmnba80smf-giaakykhgqgu.png)
![](https://habrastorage.org/webt/ku/gp/tf/kugptfloxf3f8na9fwkmer4emxs.gif)

------

### UIRelativePosition Component

Position one RectTransform relatively to another, regardless of hierarchy <br />
Optionally, positioning is based on X and/or Y, with or without offsets and with cursom anchoring <br />

![](https://habrastorage.org/webt/v4/gn/sy/v4gnsysozzqttjieorjo7zaayqc.png)

------

### UISizeBy Component

Size one RectTransform relatively to another <br />
Optionally, size is based on Width and/or Height, with or without offsets, with or without Min/Max restrictions

![](https://habrastorage.org/webt/f8/zf/rr/f8zfrrauctaegwtwfk2mxkq_k-k.png)

------


<br /><br /><br />


### //    Editor Types    //

//ConditionallyColoredGUIBlock

//ConditionallyEnabledGUIBlock

//DraggableHandler

//EditorWithSubEditors ?

//IndentBlock ?

//ReorderableCollection

//SceneClickHandler

//ScrollViewBlock ?