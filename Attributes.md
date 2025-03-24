**[AutoProperty](https://github.com/Deadcows/MyBox/wiki/Attributes#autoproperty)** — Assign fields automatically<br />
**[ButtonMethod](https://github.com/Deadcows/MyBox/wiki/Attributes#buttonmethod)** — Display button in inspector<br />
**[CharactersRange](https://github.com/Deadcows/MyBox/wiki/Attributes#charactersrange)** — Filter string field by the set of characters<br/>
**[ConditionalField](https://github.com/Deadcows/MyBox/wiki/Attributes#conditionalfield)** — Conditionally display property in inspector, based on some other property value<br />
**[ConstantsSelection](https://github.com/Deadcows/MyBox/wiki/Attributes#constantsselection)** — Popup of const, readonly or static fields and properties<br />
**[DefinedValues](https://github.com/Deadcows/MyBox/wiki/Attributes#definedvalues)** — Display Dropdown with predefined values<br />
**[DisplayInspector](https://github.com/Deadcows/MyBox/wiki/Attributes#displayinspector)** — Display one inspector inside of another<br />
**[Foldout](https://github.com/Deadcows/MyBox/wiki/Attributes#foldout)** — Group your fields in inspector<br />
**[InitializationField](https://github.com/Deadcows/MyBox/wiki/Attributes#initializationfield)** — Field that is not editable in playmode<br />
**[Tag, Layer, SpriteLayer](https://github.com/Deadcows/MyBox/wiki/Attributes#tag-layer-spritelayer)** — Dropdown with Tags, Layers or SpriteLayers<br />
**[MinMaxRange, RangedFloat and RangedInt](https://github.com/Deadcows/MyBox/wiki/Attributes#minmaxrange-rangedfloat-and-rangedint)** — Ranged sliders<br />
**[RangeVector](https://github.com/Deadcows/MyBox/wiki/Attributes#rangevector)** — Limit Vector values set in inspector to a specified range<br />
**[MaxValue, MinValue and PositiveValueOnly](https://github.com/Deadcows/MyBox/wiki/Attributes#maxvalue-minvalue-and-positivevalueonly)** — Validation for numbers and vectors<br />
**[MustBeAssigned](https://github.com/Deadcows/MyBox/wiki/Attributes#mustbeassigned)** — Automatically checks if field is assigned<br />
**[OverrideLabel](https://github.com/Deadcows/MyBox/wiki/Attributes#overridelabel)** — Change visible in Inspector field name<br />
**[ReadOnly](https://github.com/Deadcows/MyBox/wiki/Attributes#readonly)** — Draw property with disabled GUI<br />
**[RegexString](https://github.com/Deadcows/MyBox/wiki/Attributes#regexstring)** — Filter string field by the Regular Expression<br />
**[RequireTag and RequireLayer](https://github.com/Deadcows/MyBox/wiki/Attributes#requiretag-and-requirelayer)** — Automatically set Tag and Layer<br />
**[Scene](https://github.com/Deadcows/MyBox/wiki/Attributes#scene)** — Friendly way to keep Scene name as a string. See also [SceneReference type](https://github.com/Deadcows/MyBox/wiki/Types#scenereference)<br />
**[SearchableEnum](https://github.com/Deadcows/MyBox/wiki/Attributes#searchableenum)** — Nice UI for enums with lots of elements<br />
**[Separator](https://github.com/Deadcows/MyBox/wiki/Attributes#separator)** — Draw separator with or without title<br />


> Note, that in most of the cases attribute stacking is not supported **yet**.<br>
> You may try to mix several attributes on the same field and check if it's working, but further work is required to fully support this feature.

-------

### AutoProperty
Automatically assign property on Scene Save event (works best with [AutoSave Feature!](https://github.com/Deadcows/MyBox/wiki/Tools-and-Features#cleanup-empty-directories-and-autosave-features-and-some-hotkeys))<br />
When used in Prefabs will be checked on Prefab Stage Opened and Saved<br />
It can be used with ScriptableObjects, but **[you need to enable this feature](https://github.com/Deadcows/MyBox/wiki/Installation#so-processing--enable-project-scan-for-mustbeassigned-and-autoproperty-to-work-with-scriptableobjects)** in Settings.<br>

Bind and cache components and arrays of components.<br />
Allows to save some code time and gain bits of performance with absence of GetComponent calls<br />
You'll get error message if there is no matching components.<br />
Several modes are supported: </br>
* AutoPropertyMode.Children is default, similar to GetComponentsInChildren()
* AutoPropertyMode.Parent — similar to GetComponentsInParent()
* AutoPropertyMode.Scene — similar to Object.FindObjectsOfType()
* AutoPropertyMode.Asset will search for this asset type in Assets folder (won't work if disabled in settings)
* AutoPropertyMode.Any works as "Scene + Asset" modes

```c#
[AutoProperty(AutoPropertyMode.Parent)] public Rigidbody AbsentRB;
// Assuming AudioManager is "ScriptableObject Singleton" in your project
[AutoProperty(AutoPropertyMode.Asset)] public AudioManager AudioManager;
[AutoProperty] public Collider[] ChildColliders;
[AutoProperty] public GuidComponent[] ChildGuids;
```
![](https://habrastorage.org/webt/ku/a5/gd/kua5gdgcw-brlzu4q_oythqjcdk.gif)<br />
![](https://habrastorage.org/webt/1t/ln/zs/1tlnzs6sxoejqx39flqd_zpvrhk.png)

_You can disable the error message by specifying `allowEmpty` parameter_

<br />
Another use-case for this attribute:

```c#
// Automatically updated collection of types on the scene, how cool is that 😁?
[AutoProperty(AutoPropertyMode.Scene)] public Camera[] AllCamerasOnScene;
```

<br> 
You can use the predicate method to filter out the lookup.<br>
Pass the name of the method as the second parameter and the type of the class with the method as a third: 

```c#
[AutoProperty(AutoPropertyMode.Asset, nameof(EventPredicate), typeof(TestScript))]
public EventSO[] Events; // There are EventA, EventB, EventC in the project, only EventA and EventC are assigned.
public static bool EventPredicate(UnityEngine.Object obj) => obj.name != "EventB";
```

-------

### ButtonMethod
You may apply this attribute to any method and it will appear in inspector as a button. <br />
If this method returns anything, the result will be logged to the console.<br>
By default the button drawn in the bottom of the inspector, but you can change this with the first parameter. <br>

```c#
public Collider[] Colliders;

[ButtonMethod]
private string CollectColliders()
{
    Colliders = FindObjectsOfType<Collider>();
    return Colliders.Length + " Colliders found on scene, cached";
}
```
![ButtonAttribute Example][ButtonAttribute]

[ButtonAttribute]: https://habrastorage.org/webt/65/5p/it/655pit_y1cjrg9umxlxuxj5g03c.gif "ButtonAttribute Example"

#### ButtonMethod with conditions

It is possible to draw the button conditionally. Check [ConditionalField](https://github.com/Deadcows/MyBox/wiki/Attributes#conditionalfield) examples. The only difference is the additional first "DrawOrder" parameter:<br>

```c#
[MustBeAssigned] public Transform ChildTransform;

// Button shown when ChildTransform is null
[ButtonMethod(ButtonMethodDrawOrder.BeforeInspector, nameof(TargetStack), true), UsedImplicitly]
private void CreateChild()
{
    var choldGO = new GameObject(name + " Child Object");
    choldGO.transform.SetParent(transform);
    choldGO.transform.localPosition = Vector3.zero;
    ChildTransform = choldGO.transform;
}
```

-------

### CharactersRange

_See also [RegexString Attribute](https://github.com/Deadcows/MyBox/wiki/Attributes#regexstring) <br />_

Allows to restrict the string field by the set of characters<br />
Optionally, you can use several Modes: <br />

	// By default, only characters in range will be allowed
	CharactersRangeMode.Allow 
	// Characters in range will be removed from the string
	CharactersRangeMode.Disallow 
	// Highlight the field if any of the specified characters were fould
	CharactersRangeMode.WarningIfAny 
	// Highlight the field if some characters in string are not the characters from specified range
	CharactersRangeMode.WarningIfNotMatch 

Also with the third parameter you can disable "Ignore Case" option

	[CharactersRange("0123456789.-")]
	public string DigitsOnly;
	[CharactersRange("1234567890ABCDEF", CharacterRangeMode.WarningIfNotMatch)]
	public string HexValue;
		
![](https://habrastorage.org/webt/zq/ih/pb/zqihpbsop02orgsllagwhxaf9hq.gif)

Thanks to [tonygiang](https://github.com/tonygiang) for this Attribute 🤓!

-------

### ConditionalField
This attribute allows you to conditionally hide/show fields in inspector, based on some other field. <br /> 
_You may also use [ReadOnlyAttribute](https://github.com/Deadcows/MyBox/wiki/Attributes#readonly) to make field disabled instead of hiding it_ <br />

By default ConditionalField checks if "fieldToCheck" value is not null, not 0 and not empty.<br />
Basically it means "if something assigned to field A, show field B". <br />

Second parameter is "inverse", well.. to inverse the result 🙂 This one is optional <br />

You may also specify "compareValues". Very handy to check for specific enum value for example! <br />

```c#
[Separator("GameObject / Component")]
public Transform Target;
[ConditionalField(nameof(Target))]  public float TargetSpeed;
[ConditionalField(nameof(Target), inverse:true)]  public float Speed;

[Separator("Bool")]
public bool Teleport;
[ConditionalField(nameof(Teleport))] public float TeleportationDelay;

[Separator("String")]
public string Hello;
[ConditionalField(nameof(Hello), false, "Hello")] public string HelloWorld = "World! :)";
[ConditionalField(nameof(Hello))] public string HelloHint = "Print \"Hello\"!";

[Separator("Enum")] 
public AIState State = AIState.None;
[ConditionalField(nameof(State), false, AIState.Walk)] public float WalkSpeed;
[ConditionalField(nameof(State), false, AIState.Idle)] public float IdleTime;
```

![](https://habrastorage.org/webt/x9/93/gk/x993gkkz-twqu25r9o4f7gbhk6w.gif)
<br />

Thanks to [Kaynn-Cahya](https://github.com/Kaynn-Cahya) you may also specify several compare values!🤓: <br />

```c#
public AIState State = AIState.None;
[ConditionalField(nameof(State), false, AIState.Walk, AIState.Run)] public float Speed;
```

#### ConditionalField with predicate method
Alternatively, instead of using the values of other fields as conditions, you may use the predicate method for more complex scenarios: <br>

```c#
public int Value;
[ConditionalField(true, nameof(Predicate))] public string ValueIsEven;
private bool Predicate() => Value % 2 == 0;

// Example with inverse
public int Age;
[ConditionalField(true, nameof(IsChild))]
public bool HomeworkIsDone;
[ConditionalField(true, nameof(IsChild), true)]
public bool JobTaskIsDone;
```

#### ConditionalField with Arrays
There is a natural limitation in Unity preventing usage of attribute drawers (such as ConditionalField) on arrays. <br />
To handle such cases [CollectionWrapper](https://github.com/Deadcows/MyBox/blob/master/Types/CollectionWrapper.cs) was made. <br />

```c#
public bool ShowWrappedCollection;
[ConditionalField(nameof(ShowWrappedCollection))]
public GOCollection WrappedCollection;


[Serializable]
public class GOCollection : CollectionWrapper<GameObject> {}
```

![](https://habrastorage.org/webt/y7/mc/uz/y7mcuzqygtqbqo9ve3p_fbcvilg.png)

**Since Unity 2020.1 you may use generics directly** but field name won't be shown in inspector 🙄
```c#
[ConditionalField(nameof(ShowWrappedCollection))]
public CollectionWrapper<GameObject> WrappedCollection;
```

#### ConditionalField with Multiple Conditions
As it is not supported at the moment to use several ConditionalField attributes on the same field, you can utilize this overloads, to specify several conditions:

```c#
public enum Test {C, D, E}
public bool A;
public bool B;
public Test T;

[ConditionalField(nameof(A))]  public string IsA;
[ConditionalField(nameof(B), true)]  public string NotB;
[ConditionalField(nameof(A), nameof(B))]  public string AandB;
[ConditionalField(new []{nameof(A), nameof(B)}, new []{true})]   public string NotAandB;
[ConditionalField(new []{nameof(A), nameof(B)}, new []{false, true})]  public string AnotB;
[ConditionalField(new []{nameof(A), nameof(B)}, new []{true, true})]  public string NotAandNotB;
[ConditionalField(new[] { nameof(T), nameof(A), nameof(B) }, new[] { false, true, true }, Test.C )]  public string NotAandNotBButC;
```

-------

### ConstantsSelection
Allows to display a popup of const, readonly, static fields and properties defined in specified script:

```
[ConstantsSelection(typeof(PresetLayers))] public string DefaultLayer = "Default";
[ConstantsSelection(typeof(Vector3))] public Vector3 UnityDefaultVectors;
[ConstantsSelection(typeof(Color))] public Color UnityDefaultColors;

public class PresetLayers
{
	public const string Interactive = "Interactive";
	public const string Obstacle = "Obstacle";
}
```

![](https://habrastorage.org/webt/f5/ex/qp/f5exqp7_4pc2hfdnnbprzperzgq.gif)

-------

### DefinedValues

This attribute allows to display the dropdown of predefined values.<br>

You can just pass a bunch of predefined values:
```c#
[DefinedValues("Hello", "World")] 
public string IsItHelloOrWorld;

[DefinedValues(.5f, 1f, 1.5f, 2f)] 
public float SimpleFloatDropdown;
```

You can show custom text instead of actual values in the dropdown.<br>
To do so, as the first parameter ("withLabels") you should specify "true" and pass a string after every value: <br>
```c#
[DefinedValues(true, 
    -1, "Left", 0, "Undefined", 1, "Right")]
public int DefaultLookDirection;
```

But the most interesting part is the ability to use the method that will return an array of predefined values!<br>

```c#
[DefinedValues(nameof(StringTest))] public string StringSelection;

[DefinedValues(nameof(TransformTest))] public Transform ChildReference;

private string[] StringTest() => new[] { "A", "B", "C" };

private Transform[] TransformTest()
{
	var childs = transform.GetChilds();
	childs.Insert(0, null);
	return childs.ToArray();
}
```
![image](https://github.com/Deadcows/MyBox/assets/969858/71a6de17-abc0-4a6a-b8ce-69e60566e3b4)

-------

### DisplayInspector
Displays one inspector inside of another. 
It's handy if you'd like to store some settings in scriptable objects.

[DisplayInspector(displayScriptField:false)] to hide object field once assigned (useful for "single instance" settings)
```c#
[CreateAssetMenu]
public class AgentAIContextSettings : ScriptableObject
{
	public bool WanderAround;
	public float WanderDistance = 5;
}
```
```c#
[DisplayInspector]
public AgentAIContextSettings Settings;
```
Set displayScriptField to false (by default it's true) to hide property field once 
```c#
[DisplayInspector(displayScriptField:false)]
```
![DisplayInspector Example][DisplayInspector]
![DisplayInspector Example2][DisplayInspector2]

[DisplayInspector]: http://deadcow.ru/MyBox/DisplayInspector.gif "DisplayInspector Example"
[DisplayInspector2]: http://deadcow.ru/MyBox/DisplayInspector2.gif "DisplayInspector Example2"

-------

### Foldout

Group the fields in the inspector. <br>
Optionally, add "true" as a second parameter to group further fields in the same foldout:<br>

```c#
public class Player : MonoBehaviour
{
    [Foldout("Health Settings", true)] 
    public int HP;
    public int Defence;

    [Foldout("Attack Settings")] 
    public int Damage;
    [Foldout("Attack Settings")] 
    public int Piercing;
    [Foldout("Attack Settings")] 
    public float CriticalMultiplier;

    public string DisplayName;
}
```

![image](https://github.com/Deadcows/MyBox/assets/969858/2e6f690c-cc83-42fc-a04b-ca835ad7d693)

**_Note, that Foldout need to be part of MonoBehaviour or ScriptableObject, it is not intended to work in Serializable classes_**

Thanks to PixeyeHQ for this attribute! 🤓 [Official repo](https://github.com/PixeyeHQ/InspectorFoldoutGroup)

-------

### InitializationField
Field will be not editable at playmode:

```
[InitializationField] public int MaxHP;
[ReadOnly] public int CurrentHP;
```

![](https://habrastorage.org/webt/ks/l9/av/ksl9avb7obesrpino0n5h9x1dcs.png)

_69 in this example is pure random, I swear!_

-------

### Tag, Layer, SpriteLayer
```c#
[Tag]
public string Tag;
[Layer]
public int Layer;
[SpriteLayerAttribute]
public int SortingLayer;
```
![Layer Example][Layer]

[Layer]: https://habrastorage.org/webt/gj/is/yh/gjisyhaqi3hgzrghuvt3ppevfs8.gif "Layer Example"

-------

### MinMaxRange, RangedFloat and RangedInt
by [Richard Fine](https://bitbucket.org/richardfine/scriptableobjectdemo)

```c#
public class RandomisedHealth : MonoBehaviour
{
	[MinMaxRange(80, 120)] 
	// Will be set to 90-100 by default in inspector
	public RangedInt Health = new RangedInt(90, 100); 
	[MinMaxRange(0, 1)] 
	public RangedFloat Raito;
}
```
![MinMaxRange Example][MinMaxRange]

[MinMaxRange]: http://deadcow.ru/MyBox/MinMaxRange.gif "MinMaxRange Example"

-------

### RangeVector

Limit Vector values set in inspector to a specified range.<br>
Works with Vector2/3 and with VectorInt versions. <br>

```c#
[RangeVector(new float[] { -1, -2 }, new float[] { 2, 1 })]
public Vector2 RangedFloat;
```

-------

### MaxValue, MinValue and PositiveValueOnly

These attributes works with numbers and vectors

```c#
[PositiveValueOnly]
public Vector2 ScanRange;
[PositiveValueOnly]
public float ChaseSpeed;
```
![PositiveValueOnly Example][PositiveValueOnly]

[PositiveValueOnly]: https://habrastorage.org/webt/kj/g_/tx/kjg_tx0agin62_9grlpebcrpzi4.gif "PositiveValueOnly Example"

-------

### MustBeAssigned
Previously I used a lot of Debug.Assert() in Awake to ensure that all desired values are assigned through inspector.
Now I just use MustBeAssigned. <br>
It can be used with ScriptableObjects as well, but **[you need to enable this feature](https://github.com/Deadcows/MyBox/wiki/Installation#so-processing--enable-project-scan-for-mustbeassigned-and-autoproperty-to-work-with-scriptableobjects)** in Settings.<br>

It triggers on value types with default values, null refs, empty arrays and strings
```c#
[MustBeAssigned]
public MonoBehaviour MyScript;
[MustBeAssigned]
public float MyFloat;
```
![MustBeAssigned Example][MustBeAssigned]

[MustBeAssigned]: http://deadcow.ru/MyBox/MustBeAssigned.png "MustBeAssigned Example"

-------

### OverrideLabel

Change visible in Inspector field name:<br />

	OverrideLabel("GUID")]
	public string InternalGUID;

![](https://habrastorage.org/webt/ce/w6/yq/cew6yqilpdh_76lvs2j_ob74ocq.png)

originally made to fix [serialized properties naming issue](https://forum.unity.com/threads/c-7-3-field-serializefield-support.573988/)

-------

### ReadOnly
Disallow field edit in Inspector. <br />
Might also work just like [ConditionalAttribute](https://github.com/Deadcows/MyBox/wiki/Attributes#conditionalfield) to make field disabled, based on some other field value.


```c#
public float InitialHealth = 100;
[ReadOnly]
public float CurrentHealth;
```
![ReadOnly Example][ReadOnly]

[ReadOnly]: http://deadcow.ru/MyBox/ReadOnly.png "ReadOnly Example"

-------

### RegexString

_See also [CharactersRange Attribute](https://github.com/Deadcows/MyBox/wiki/Attributes#characterrange)_

Allows to apply Regular Expression rule to the string field<br />
Optionally, you can use several Modes: <br />

	// By default, keep only parts of the string that Match the Expression
	RegexStringMode.Match
	// Remove from the string parts that not match the Expression
	RegexStringMode.Replace
	// Highlight the field if any of the parts of the string matching the Expression
	RegexStringMode.WarningIfMatch
	// Highlight the field if some parts of the string not matching the Expression
	RegexStringMode.WarningIfNotMatch

Also with the third parameter you can specify [RegexOprions](https://docs.microsoft.com/en-us/dotnet/api/system.text.regularexpressions.regexoptions?view=net-5.0) for validator

	[RegexString(MyRegex.FloatingNumber)] 
	public string MatchDigit;
	[RegexString(@"\d+", RegexStringMode.Replace)]
	public string WithoutNumbers;
	[RegexString("[a-zA-Z]+", RegexStringMode.WarningIfNotMatch)] 
	public string Name;
	[RegexString(MyRegex.Email, RegexStringMode.WarningIfNotMatch)]
	public string Email;

![](https://habrastorage.org/webt/ph/5m/ga/ph5mgabq3nekln4ezlaturf-no0.gif)


-------

### RequireTag and RequireLayer
```c#
[RequireLayer("Interactive")]
[RequireTag("Acquirable")]
public class PickupItem : MonoBehaviour { ... }
```
This attributes will set layer and tag of GameObject with such script on playmode.<br />
Changes will persist when you will exit playmode<br />

You may use layer index instead of a name <br />

_only works on objects present on scene initially, won't work on objects instantiated during playmode_

-------

### Scene 
Use with a string to display a popup of scenes, that listed in BuildSettings

```c#
[Scene]
public string SceneA;
```

![image](https://github.com/Deadcows/MyBox/assets/969858/2f62b822-1b21-48ca-960f-9a9579b59d13)


_Consider to use [SceneReference type](https://github.com/Deadcows/MyBox/wiki/Types#scenereference) instead as it keeps scene reference if Scene is renamed_

-------

### SearchableEnum
by incredible [Ryan Hipple](https://github.com/roboryantron/UnityEditorJunkie)

```c#
[SearchableEnum]
public KeyCode SearchableKeyCode;
```

Also, if you want to make your enum to be searchable by default you can utilize **SearchableEnumDrawer** by making [PropertyDrawer](https://docs.unity3d.com/ScriptReference/PropertyDrawer.html):
```c#
public enum TestEnum {A, B, C, D}

// Put CustomDrawer in Editor folder or wrap with ifdef
#if UNITY_EDITOR
[UnityEditor.CustomPropertyDrawer(typeof(TestEnum))] 
public class TestEnumDrawer : MyBox.EditorTools.SearchableEnumDrawer {}
#endif

// And use it as usual, without [SearchableEnum]
public TestEnum SearchableField;
```

![SearchableEnum Example][SearchableEnum]

[SearchableEnum]: https://user-images.githubusercontent.com/20144789/39614240-5e844c24-4f3c-11e8-998a-e0fbf969ddd4.gif "SearchableEnum Example"

-------

### Separator
Decorative separator. May be with or without the title

![Separator Example][Separator]

[Separator]: http://deadcow.ru/MyBox/Separator.png "Separator Example"
