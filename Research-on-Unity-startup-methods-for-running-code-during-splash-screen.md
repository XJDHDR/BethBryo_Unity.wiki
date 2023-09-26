# The problem
The usual way of running code in a Unity project depends on whether you are running your code in GameObjects or Systems:
* For GameObjects, you attach your scripts to a GameObject, then place your code inside either a Start() or Update() method, depending on if you want the code to run once in it's lifetime, or once every frame. If you have any GameObjects defined in the scene that Unity loads at startup, any scripts attached to those GameObjects will run from the moment you start the game.
* For Systems, you derive your classes from SystemBase. At this point, you then have to add an OnUpdate method which will run at intervals defined by the UpdateGroup your system is part of. By default, systems are in the SimulationSystemGroup, which means OpUpdate will run once per frame (unless [measures are taken that prevent this](https://docs.unity3d.com/Packages/com.unity.entities@1.0/api/Unity.Entities.SystemBase.OnUpdate.html)). 

When you start your game, free versions of Unity will show a splash screen before drawing content related to the game. The main problem I've observed is that this splash screen also blocks all MonoBehaviour and System methods from running until finished.

It would help a great deal if code could be executed in the background while the splash screen is running. This could be used to, for example, load resources in the background and shorten the time the game takes to start up. So is there a way to run code while the splash screen is running?


# The solution
The answer is yes. However, this requires using methods that aren't associated with MonoBehaviour or SystemBase. I'm currently aware of two:

## Constructors
A feature built into C# is a class Constructor. This is a method that runs when an instance of that class is created, and is generally used to populate fields with any data required for the class' methods or properties. However, any code can technically be executed inside a constructor, including invocations of other methods outside the class.

## RuntimeInitializeOnLoadMethod Attribute
Another way of executing methods in Unity is through the [RuntimeInitializeOnLoadMethod Attribute](https://docs.unity3d.com/ScriptReference/RuntimeInitializeOnLoadMethodAttribute.html). This can be added to any static method that takes no arguments and returns nothing. The engine will then execute these methods once during startup through Reflection. This Attribute has an argument that can optionally be used to define the [RuntimeInitializeLoadType](https://docs.unity3d.com/ScriptReference/RuntimeInitializeLoadType.html), which is used to change the point during the engine's startup procedure that the method executes. 

If the RuntimeInitializeLoadType is left at it's default value, the documentation indicates that the method will be executed after the Awake method. However, if the argument is set to something else, the method will run at different times.

You may find more info about this Attribute [here](https://uninomicon.com/runtimeinitializeonload).


# Tests
I ran four tests. All of them involved the following:
* A MonoBehaviour test script attached to a GameObject placed in the scene which is loaded at startup. This script has a Static and Instance constructor defined, as well as an Awake, Start, OnEnable and Update method.
* Three systems with no restraints on when their OnUpdate method can run. One ran in the default SystemGroup, while the other two ran in the FixedStepSimulationSystemGroup and LateSimulationSystemGroup, respectively. Each System has a Static and Instance constructor defined, as well as an OnCreate and OnUpdate method.
* A Static Class with six methods decorated with the RuntimeInitializeOnLoadMethod Attribute (one for each of the RuntimeInitializeLoadType options available), as well as a Static constructor.
* Finally, I have one last MonoBehaviour script attached to a GameObject placed in the scene which is loaded at startup. This script contains a static field that creates and starts a StopWatch instance. This is kept separate from the other classes to ensure that any processes which initialise the StopWatch don't affect Constructors in those scripts.

These script were tasked with measuring the amount of time that had elapsed between the StopWatch being initialised, and the method in question being executed.
* The first test measured how long after the StopWatch was created the above methods executed.
* The second test also measured the impact of adding a 1.5 second Sleep call to each method to measure the impacts of some simulated long running pieces of code on the engine, and what effect they had on the rest of the engine.
* The final test involved each of the above methods creating a separate thread that runs a 1 second Sleep call, to test the impact on startup performance that this had versus Test 2.

Each of the above tests were run in both the Player and Editor. The Player version was built using the default Windows x64 settings. The Editor version was run in the Windows Editor with Domain Reloading disabled and enabled. All of these tests were done using Unity 2022.3.9


# Results
## Results all tests had in common
All of these examples were taken from Test 1. The other tests printed equivalent messages. All of these were also regardless of whether Domain Reloading was enabled or disabled.

These two messages were printed in the Editor's console after building the player:
* <TEST_WARN>: MainGoScript Constructor just ran: 16581ms
* <TEST_WARN>: MainGoScript Constructor just ran: 18072ms

These two messages were printed in the console after launching the Editor, and after any script was recompiled:
* <TEST_WARN>: MainGoScript Static Constructor just ran: 0ms
* <TEST_WARN>: MainGoScript Constructor just ran: 1ms


## Test 1
These are the results of running the first script noted in the "**Testing code**" section.

### Build results:
* <TEST_WARN>: RuntimeInitializeOnLoadMethods Static Constructor just ran: 0ms
* <TEST_WARN>: SubsystemRegistration just ran: 1ms
* <TEST_WARN>: AfterAssembliesLoaded just ran: 61ms
* <TEST_WARN>: BeforeSplashScreen just ran: 86ms
* <TEST_WARN>: MainGoScript Static Constructor just ran: 94ms
* <TEST_WARN>: MainGoScript Constructor just ran: 95ms
* <TEST_WARN>: NoDecorationSystem Static Constructor just ran: 2314ms
* <TEST_WARN>: NoDecorationSystem Constructor just ran: 2314ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Static Constructor just ran: 2316ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Constructor just ran: 2316ms
* <TEST_WARN>: LateSimulationSystemGroup Static Constructor just ran: 2317ms
* <TEST_WARN>: LateSimulationSystemGroup Constructor just ran: 2317ms
* <TEST_WARN>: NoDecorationSystem OnCreate just ran: 2327ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just ran: 2347ms
* <TEST_WARN>: LateSimulationSystemGroup OnCreate just ran: 2348ms
* <TEST_WARN>: BeforeSceneLoad just ran: 2359ms
* <TEST_WARN>: Awake just ran: 2359ms
* <TEST_WARN>: OnEnable just ran: 2359ms
* <TEST_WARN>: AfterSceneLoad just ran: 2363ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just ran: 2363ms
* <TEST_WARN>: Start just ran: 2881ms
* <TEST_WARN>: FixedUpdate just ran: 2882ms
* <TEST_WARN>: Update just ran: 2885ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just ran: 2886ms
* <TEST_WARN>: NoDecorationSystem OnUpdate just ran: 2887ms
* <TEST_WARN>: LateSimulationSystemGroup OnUpdate just ran: 2890ms
* <TEST_WARN>: LateUpdate just ran: 2890ms


### Editor results with Domain Reloading enabled:
These were printed after entering Play mode:
* <TEST_WARN>: MainGoScript Static Constructor just ran: 0ms
* <TEST_WARN>: MainGoScript Constructor just ran: 3ms
* <TEST_WARN>: MainGoScript Constructor just ran: 1451ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethods Static Constructor just ran: 1456ms
* <TEST_WARN>: SubsystemRegistration just ran: 1456ms
* <TEST_WARN>: AfterAssembliesLoaded just ran: 1456ms
* <TEST_WARN>: BeforeSplashScreen just ran: 1456ms
* <TEST_WARN>: NoDecorationSystem Static Constructor just ran: 1565ms
* <TEST_WARN>: NoDecorationSystem Constructor just ran: 1565ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Static Constructor just ran: 1569ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Constructor just ran: 1569ms
* <TEST_WARN>: LateSimulationSystemGroup Static Constructor just ran: 1569ms
* <TEST_WARN>: LateSimulationSystemGroup Constructor just ran: 1569ms
* <TEST_WARN>: NoDecorationSystem OnCreate just ran: 1604ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just ran: 1625ms
* <TEST_WARN>: LateSimulationSystemGroup OnCreate just ran: 1627ms
* <TEST_WARN>: BeforeSceneLoad just ran: 1641ms
* <TEST_WARN>: Awake just ran: 1641ms
* <TEST_WARN>: OnEnable just ran: 1641ms
* <TEST_WARN>: AfterSceneLoad just ran: 1815ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just ran: 1816ms
* <TEST_WARN>: Start just ran: 1842ms
* <TEST_WARN>: FixedUpdate just ran: 1842ms
* <TEST_WARN>: Update just ran: 1845ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just ran: 1847ms
* <TEST_WARN>: NoDecorationSystem OnUpdate just ran: 1848ms
* <TEST_WARN>: LateSimulationSystemGroup OnUpdate just ran: 1852ms
* <TEST_WARN>: LateUpdate just ran: 1852ms

Finally, this message was printed after exiting Play Mode:
* <TEST_WARN>: MainGoScript Constructor just ran: 8949ms


### Editor results with Domain Reloading disabled:
With Domain Reloading disabled, things changed somewhat.

Messages similar to the following were printed after entering Play mode for the first time (after launching the Editor or disabling Domain Reloading):
* <TEST_WARN>: MainGoScript Constructor just ran: 103120ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethods Static Constructor just ran: 103122ms
* <TEST_WARN>: SubsystemRegistration just ran: 103122ms
* <TEST_WARN>: AfterAssembliesLoaded just ran: 103122ms
* <TEST_WARN>: BeforeSplashScreen just ran: 103122ms
* <TEST_WARN>: NoDecorationSystem Static Constructor just ran: 103233ms
* <TEST_WARN>: NoDecorationSystem Constructor just ran: 103233ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Static Constructor just ran: 103237ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Constructor just ran: 103237ms
* <TEST_WARN>: LateSimulationSystemGroup Static Constructor just ran: 103238ms
* <TEST_WARN>: LateSimulationSystemGroup Constructor just ran: 103238ms
* <TEST_WARN>: NoDecorationSystem OnCreate just ran: 103268ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just ran: 103294ms
* <TEST_WARN>: LateSimulationSystemGroup OnCreate just ran: 103295ms
* <TEST_WARN>: BeforeSceneLoad just ran: 103305ms
* <TEST_WARN>: Awake just ran: 103305ms
* <TEST_WARN>: OnEnable just ran: 103305ms
* <TEST_WARN>: AfterSceneLoad just ran: 103476ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just ran: 103477ms
* <TEST_WARN>: Start just ran: 103498ms
* <TEST_WARN>: FixedUpdate just ran: 103498ms
* <TEST_WARN>: Update just ran: 103500ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just ran: 103502ms
* <TEST_WARN>: NoDecorationSystem OnUpdate just ran: 103503ms
* <TEST_WARN>: LateSimulationSystemGroup OnUpdate just ran: 103507ms
* <TEST_WARN>: LateUpdate just ran: 103507ms

Finally, this message was printed after exiting Play Mode:
* <TEST_WARN>: MainGoScript Constructor just ran: 120311ms


Subsequent Play Mode runs without restarting the Editor gave results similar to the following:
* <TEST_WARN>: MainGoScript Constructor just ran: 245690ms
* <TEST_WARN>: SubsystemRegistration just ran: 245691ms
* <TEST_WARN>: AfterAssembliesLoaded just ran: 245691ms
* <TEST_WARN>: BeforeSplashScreen just ran: 245691ms
* <TEST_WARN>: NoDecorationSystem Constructor just ran: 245692ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Constructor just ran: 245693ms
* <TEST_WARN>: LateSimulationSystemGroup Constructor just ran: 245693ms
* <TEST_WARN>: NoDecorationSystem OnCreate just ran: 245694ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just ran: 245697ms
* <TEST_WARN>: LateSimulationSystemGroup OnCreate just ran: 245697ms
* <TEST_WARN>: BeforeSceneLoad just ran: 245697ms
* <TEST_WARN>: Awake just ran: 245697ms
* <TEST_WARN>: OnEnable just ran: 245697ms
* <TEST_WARN>: AfterSceneLoad just ran: 245869ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just ran: 245869ms
* <TEST_WARN>: Start just ran: 245870ms
* <TEST_WARN>: FixedUpdate just ran: 245870ms
* <TEST_WARN>: Update just ran: 245870ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just ran: 245870ms
* <TEST_WARN>: NoDecorationSystem OnUpdate just ran: 245870ms
* <TEST_WARN>: LateSimulationSystemGroup OnUpdate just ran: 245871ms
* <TEST_WARN>: LateUpdate just ran: 245871ms

Ending with this after exiting Play Mode:
* <TEST_WARN>: MainGoScript Constructor just ran: 258847ms

Keep in mind that these results don't indicate the Editor taking hundreds of seconds to enter Play Mode. It happened pretty much instantly on my PC (and definitely faster than with Domain Reloading enabled).


## Test 2
These are the results of running the second script noted in the "**Testing code**" section.

### Build results:
* <TEST_WARN>: RuntimeInitializeOnLoadMethods Static Constructor just started running: 0ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: RuntimeInitializeOnLoadMethods Static Constructor just finished running: 1518ms
* <TEST_WARN>: SubsystemRegistration just started running: 1518ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: SubsystemRegistration just finished running: 3033ms
* <TEST_WARN>: AfterAssembliesLoaded just started running: 3095ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: AfterAssembliesLoaded just finished running: 4603ms
* <TEST_WARN>: BeforeSplashScreen just started running: 4626ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: BeforeSplashScreen just finished running: 6128ms
* <TEST_WARN>: MainGoScript Static Constructor just started running: 6132ms , Thread info: Name: , ID: 4, Priority: Normal, IsBackground: False
* <TEST_WARN>: MainGoScript Static Constructor just finished running: 7632ms
* <TEST_WARN>: MainGoScript Constructor just started running: 7632ms , Thread info: Name: , ID: 4, Priority: Normal, IsBackground: False
* <TEST_WARN>: MainGoScript Constructor just finished running: 9132ms
* <TEST_WARN>: NoDecorationSystem Static Constructor just started running: 9353ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: NoDecorationSystem Static Constructor just finished running: 10855ms
* <TEST_WARN>: NoDecorationSystem Constructor just started running: 10855ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: NoDecorationSystem Constructor just finished running: 12355ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Static Constructor just started running: 12358ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: FixedStepSimulationSystemGroup Static Constructor just finished running: 13860ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Constructor just started running: 13860ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: FixedStepSimulationSystemGroup Constructor just finished running: 15360ms
* <TEST_WARN>: LateSimulationSystemGroup Static Constructor just started running: 15360ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: LateSimulationSystemGroup Static Constructor just finished running: 16860ms
* <TEST_WARN>: LateSimulationSystemGroup Constructor just started running: 16860ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: LateSimulationSystemGroup Constructor just finished running: 18361ms
* <TEST_WARN>: NoDecorationSystem OnCreate just started running: 18372ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: NoDecorationSystem OnCreate just finished running: 19872ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just started running: 19893ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just finished running: 21392ms
* <TEST_WARN>: LateSimulationSystemGroup OnCreate just started running: 21393ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: LateSimulationSystemGroup OnCreate just finished running: 22893ms
* <TEST_WARN>: BeforeSceneLoad just started running: 22906ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: BeforeSceneLoad just finished running: 24408ms
* <TEST_WARN>: Awake just started running: 24408ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: Awake just finished running: 25908ms
* <TEST_WARN>: OnEnable just started running: 25909ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: OnEnable just finished running: 27409ms
* <TEST_WARN>: AfterSceneLoad just started running: 27413ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: AfterSceneLoad just finished running: 28913ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just started running: 28913ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just finished running: 30414ms
* <TEST_WARN>: Start just started running: 30946ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: Start just finished running: 32446ms
* <TEST_WARN>: FixedUpdate just started running: 32447ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: FixedUpdate just finished running: 33946ms
* <TEST_WARN>: Update just started running: 33950ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: Update just finished running: 35452ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just started running: 35454ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just finished running: 36953ms
* <TEST_WARN>: NoDecorationSystem OnUpdate just started running: 36955ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: NoDecorationSystem OnUpdate just finished running: 38454ms
* <TEST_WARN>: LateSimulationSystemGroup OnUpdate just started running: 38458ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: LateSimulationSystemGroup OnUpdate just finished running: 39958ms
* <TEST_WARN>: LateUpdate just started running: 39958ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: LateUpdate just finished running: 41458ms

In addition to the above, the Player took noticeably longer than usual to create an icon on the taskbar, and create a window once the taskbar icon appeared. After that, it hung on what appeared to be the first frame of the splash screen for a few dozen seconds before skipping to the game camera's view.


### Editor results with Domain Reloading enabled:
These were printed after entering Play mode:
* <TEST_WARN>: MainGoScript Static Constructor just started running: 0ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: MainGoScript Static Constructor just finished running: 1505ms
* <TEST_WARN>: MainGoScript Constructor just started running: 1506ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: MainGoScript Constructor just finished running: 3006ms
* <TEST_WARN>: MainGoScript Constructor just started running: 4507ms , Thread info: Name: , ID: 1171, Priority: Normal, IsBackground: False
* <TEST_WARN>: MainGoScript Constructor just finished running: 6007ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethods Static Constructor just started running: 6013ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: RuntimeInitializeOnLoadMethods Static Constructor just finished running: 7514ms
* <TEST_WARN>: SubsystemRegistration just started running: 7514ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: SubsystemRegistration just finished running: 9015ms
* <TEST_WARN>: AfterAssembliesLoaded just started running: 9015ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: AfterAssembliesLoaded just finished running: 10515ms
* <TEST_WARN>: BeforeSplashScreen just started running: 10515ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: BeforeSplashScreen just finished running: 12015ms
* <TEST_WARN>: NoDecorationSystem Static Constructor just started running: 12130ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: NoDecorationSystem Static Constructor just finished running: 13630ms
* <TEST_WARN>: NoDecorationSystem Constructor just started running: 13631ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: NoDecorationSystem Constructor just finished running: 15131ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Static Constructor just started running: 15136ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: FixedStepSimulationSystemGroup Static Constructor just finished running: 16636ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Constructor just started running: 16636ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: FixedStepSimulationSystemGroup Constructor just finished running: 18137ms
* <TEST_WARN>: LateSimulationSystemGroup Static Constructor just started running: 18137ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: LateSimulationSystemGroup Static Constructor just finished running: 19639ms
* <TEST_WARN>: LateSimulationSystemGroup Constructor just started running: 19639ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: LateSimulationSystemGroup Constructor just finished running: 21139ms
* <TEST_WARN>: NoDecorationSystem OnCreate just started running: 21171ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: NoDecorationSystem OnCreate just finished running: 22670ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just started running: 22696ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just finished running: 24196ms
* <TEST_WARN>: LateSimulationSystemGroup OnCreate just started running: 24198ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: LateSimulationSystemGroup OnCreate just finished running: 25698ms
* <TEST_WARN>: BeforeSceneLoad just started running: 25714ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: BeforeSceneLoad just finished running: 27214ms
* <TEST_WARN>: Awake just started running: 27215ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: Awake just finished running: 28715ms
* <TEST_WARN>: OnEnable just started running: 28715ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: OnEnable just finished running: 30215ms
* <TEST_WARN>: AfterSceneLoad just started running: 30391ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: AfterSceneLoad just finished running: 31892ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just started running: 31892ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just finished running: 33392ms
* <TEST_WARN>: Start just started running: 33441ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: Start just finished running: 34941ms
* <TEST_WARN>: FixedUpdate just started running: 34942ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: FixedUpdate just finished running: 36443ms
* <TEST_WARN>: Update just started running: 36446ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: Update just finished running: 37947ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just started running: 37950ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just finished running: 39450ms
* <TEST_WARN>: NoDecorationSystem OnUpdate just started running: 39452ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: NoDecorationSystem OnUpdate just finished running: 40952ms
* <TEST_WARN>: LateSimulationSystemGroup OnUpdate just started running: 40957ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: LateSimulationSystemGroup OnUpdate just finished running: 42457ms
* <TEST_WARN>: LateUpdate just started running: 42457ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: LateUpdate just finished running: 43958ms

Finally, these messages were printed after exiting Play Mode:
* <TEST_WARN>: MainGoScript Constructor just started running: 82632ms , Thread info: Name: , ID: 1172, Priority: Normal, IsBackground: False
* <TEST_WARN>: MainGoScript Constructor just finished running: 84132ms

The Editor took a significantly long time to enter Play mode. According to the progress bar that appeared, most of that time (around 45s) was spent executing the [Application.EnterPlaymode](https://docs.unity3d.com/ScriptReference/EditorApplication.EnterPlaymode.html) method. Exiting Play Mode also took around 1 second longer to exit Play Mode than usual.


### Editor results with Domain Reloading disabled:
With Domain Reloading disabled, things changed somewhat.

Messages similar to the following were printed after entering Play mode for the first time (after launching the Editor or disabling Domain Reloading):
* <TEST_WARN>: MainGoScript Constructor just started running: 83721ms , Thread info: Name: , ID: 49, Priority: Normal, IsBackground: False
* <TEST_WARN>: MainGoScript Constructor just finished running: 85221ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethods Static Constructor just started running: 85223ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: RuntimeInitializeOnLoadMethods Static Constructor just finished running: 86724ms
* <TEST_WARN>: SubsystemRegistration just started running: 86724ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: SubsystemRegistration just finished running: 88224ms
* <TEST_WARN>: AfterAssembliesLoaded just started running: 88224ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: AfterAssembliesLoaded just finished running: 89725ms
* <TEST_WARN>: BeforeSplashScreen just started running: 89725ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: BeforeSplashScreen just finished running: 91226ms
* <TEST_WARN>: NoDecorationSystem Static Constructor just started running: 91338ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: NoDecorationSystem Static Constructor just finished running: 92838ms
* <TEST_WARN>: NoDecorationSystem Constructor just started running: 92839ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: NoDecorationSystem Constructor just finished running: 94339ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Static Constructor just started running: 94343ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: FixedStepSimulationSystemGroup Static Constructor just finished running: 95844ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Constructor just started running: 95844ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: FixedStepSimulationSystemGroup Constructor just finished running: 97345ms
* <TEST_WARN>: LateSimulationSystemGroup Static Constructor just started running: 97345ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: LateSimulationSystemGroup Static Constructor just finished running: 98845ms
* <TEST_WARN>: LateSimulationSystemGroup Constructor just started running: 98846ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: LateSimulationSystemGroup Constructor just finished running: 100346ms
* <TEST_WARN>: NoDecorationSystem OnCreate just started running: 100378ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: NoDecorationSystem OnCreate just finished running: 101878ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just started running: 101905ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just finished running: 103405ms
* <TEST_WARN>: LateSimulationSystemGroup OnCreate just started running: 103407ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: LateSimulationSystemGroup OnCreate just finished running: 104906ms
* <TEST_WARN>: BeforeSceneLoad just started running: 104917ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: BeforeSceneLoad just finished running: 106418ms
* <TEST_WARN>: Awake just started running: 106419ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: Awake just finished running: 107920ms
* <TEST_WARN>: OnEnable just started running: 107920ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: OnEnable just finished running: 109420ms
* <TEST_WARN>: AfterSceneLoad just started running: 109594ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: AfterSceneLoad just finished running: 111094ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just started running: 111094ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just finished running: 112594ms
* <TEST_WARN>: Start just started running: 112616ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: Start just finished running: 114117ms
* <TEST_WARN>: FixedUpdate just started running: 114117ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: FixedUpdate just finished running: 115617ms
* <TEST_WARN>: Update just started running: 115620ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: Update just finished running: 117120ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just started running: 117122ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just finished running: 118623ms
* <TEST_WARN>: NoDecorationSystem OnUpdate just started running: 118626ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: NoDecorationSystem OnUpdate just finished running: 120127ms
* <TEST_WARN>: LateSimulationSystemGroup OnUpdate just started running: 120132ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: LateSimulationSystemGroup OnUpdate just finished running: 121632ms
* <TEST_WARN>: LateUpdate just started running: 121632ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: LateUpdate just finished running: 123134ms

Finally, this message was printed after exiting Play Mode:
* <TEST_WARN>: MainGoScript Constructor just started running: 219021ms , Thread info: Name: , ID: 50, Priority: Normal, IsBackground: False
* <TEST_WARN>: MainGoScript Constructor just finished running: 220522ms


Subsequent Play Mode runs without restarting the Editor gave results similar to the following:
* <TEST_WARN>: MainGoScript Constructor just started running: 381517ms , Thread info: Name: , ID: 51, Priority: Normal, IsBackground: False
* <TEST_WARN>: MainGoScript Constructor just finished running: 383017ms
* <TEST_WARN>: SubsystemRegistration just started running: 383017ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: SubsystemRegistration just finished running: 384518ms
* <TEST_WARN>: AfterAssembliesLoaded just started running: 384518ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: AfterAssembliesLoaded just finished running: 386018ms
* <TEST_WARN>: BeforeSplashScreen just started running: 386019ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: BeforeSplashScreen just finished running: 387519ms
* <TEST_WARN>: NoDecorationSystem Constructor just started running: 387520ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: NoDecorationSystem Constructor just finished running: 389020ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Constructor just started running: 389021ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: FixedStepSimulationSystemGroup Constructor just finished running: 390522ms
* <TEST_WARN>: LateSimulationSystemGroup Constructor just started running: 390522ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: LateSimulationSystemGroup Constructor just finished running: 392023ms
* <TEST_WARN>: NoDecorationSystem OnCreate just started running: 392024ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: NoDecorationSystem OnCreate just finished running: 393525ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just started running: 393530ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just finished running: 395031ms
* <TEST_WARN>: LateSimulationSystemGroup OnCreate just started running: 395031ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: LateSimulationSystemGroup OnCreate just finished running: 396531ms
* <TEST_WARN>: BeforeSceneLoad just started running: 396532ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: BeforeSceneLoad just finished running: 398032ms
* <TEST_WARN>: Awake just started running: 398032ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: Awake just finished running: 399532ms
* <TEST_WARN>: OnEnable just started running: 399533ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: OnEnable just finished running: 401032ms
* <TEST_WARN>: AfterSceneLoad just started running: 401201ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: AfterSceneLoad just finished running: 402702ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just started running: 402702ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just finished running: 404202ms
* <TEST_WARN>: Start just started running: 404203ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: Start just finished running: 405702ms
* <TEST_WARN>: FixedUpdate just started running: 405703ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: FixedUpdate just finished running: 407203ms
* <TEST_WARN>: Update just started running: 407203ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: Update just finished running: 408704ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just started running: 408704ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just finished running: 410204ms
* <TEST_WARN>: NoDecorationSystem OnUpdate just started running: 410204ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: NoDecorationSystem OnUpdate just finished running: 411704ms
* <TEST_WARN>: LateSimulationSystemGroup OnUpdate just started running: 411705ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: LateSimulationSystemGroup OnUpdate just finished running: 413205ms
* <TEST_WARN>: LateUpdate just started running: 413205ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: LateUpdate just finished running: 414707ms

Ending with this after exiting Play Mode:
* <TEST_WARN>: MainGoScript Constructor just started running: 431266ms , Thread info: Name: , ID: 52, Priority: Normal, IsBackground: False
* <TEST_WARN>: MainGoScript Constructor just finished running: 432767ms

Same as with Domain Reloading enabled, it took a significantly long time to enter Play mode, and around 1 second longer to exit. However, a progress bar didn't appear this time.


## Test 3
These are the results of running the third script noted in the "**Testing code**" section.

### Build results:
* <TEST_WARN>: RuntimeInitializeOnLoadMethods Static Constructor just ran: 0ms
* <TEST_WARN>: SubsystemRegistration just ran: 2ms
* <TEST_WARN>: SubsystemRegistration just started running in background: 5ms , Thread info: Name: Thread Pool Worker, ID: 5, Priority: Normal, IsBackground: True
* <TEST_WARN>: RuntimeInitializeOnLoadMethods Static Constructor just started running in background: 5ms , Thread info: Name: Thread Pool Worker, ID: 4, Priority: Normal, IsBackground: True
* <TEST_WARN>: AfterAssembliesLoaded just ran: 56ms
* <TEST_WARN>: AfterAssembliesLoaded just started running in background: 56ms , Thread info: Name: Thread Pool Worker, ID: 7, Priority: Normal, IsBackground: True
* <TEST_WARN>: BeforeSplashScreen just ran: 76ms
* <TEST_WARN>: BeforeSplashScreen just started running in background: 77ms , Thread info: Name: Thread Pool Worker, ID: 6, Priority: Normal, IsBackground: True
* <TEST_WARN>: MainGoScript Static Constructor just ran: 82ms
* <TEST_WARN>: MainGoScript Static Constructor just started running in background: 82ms , Thread info: Name: Thread Pool Worker, ID: 9, Priority: Normal, IsBackground: True
* <TEST_WARN>: MainGoScript Constructor just ran: 82ms
* <TEST_WARN>: MainGoScript Constructor just started running in background: 82ms , Thread info: Name: Thread Pool Worker, ID: 11, Priority: Normal, IsBackground: True
* <TEST_WARN>: SubsystemRegistration just finished running in background: 1520ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethods Static Constructor just finished running in background: 1520ms
* <TEST_WARN>: AfterAssembliesLoaded just finished running in background: 1567ms
* <TEST_WARN>: MainGoScript Static Constructor just finished running in background: 1583ms
* <TEST_WARN>: BeforeSplashScreen just finished running in background: 1583ms
* <TEST_WARN>: MainGoScript Constructor just finished running in background: 1583ms
* <TEST_WARN>: NoDecorationSystem Static Constructor just ran: 2260ms
* <TEST_WARN>: NoDecorationSystem Constructor just ran: 2260ms
* <TEST_WARN>: NoDecorationSystem Static Constructor just started running in background: 2260ms , Thread info: Name: Thread Pool Worker, ID: 7, Priority: Normal, IsBackground: True
* <TEST_WARN>: NoDecorationSystem Constructor just started running in background: 2260ms , Thread info: Name: Thread Pool Worker, ID: 4, Priority: Normal, IsBackground: True
* <TEST_WARN>: FixedStepSimulationSystemGroup Static Constructor just ran: 2262ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Constructor just ran: 2262ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Static Constructor just started running in background: 2262ms , Thread info: Name: Thread Pool Worker, ID: 11, Priority: Normal, IsBackground: True
* <TEST_WARN>: FixedStepSimulationSystemGroup Constructor just started running in background: 2262ms , Thread info: Name: Thread Pool Worker, ID: 12, Priority: Normal, IsBackground: True
* <TEST_WARN>: LateSimulationSystemGroup Static Constructor just ran: 2262ms
* <TEST_WARN>: LateSimulationSystemGroup Constructor just ran: 2262ms
* <TEST_WARN>: LateSimulationSystemGroup Static Constructor just started running in background: 2262ms , Thread info: Name: Thread Pool Worker, ID: 5, Priority: Normal, IsBackground: True
* <TEST_WARN>: LateSimulationSystemGroup Constructor just started running in background: 2262ms , Thread info: Name: Thread Pool Worker, ID: 6, Priority: Normal, IsBackground: True
* <TEST_WARN>: NoDecorationSystem OnCreate just ran: 2272ms
* <TEST_WARN>: NoDecorationSystem OnCreate just started running in background: 2273ms , Thread info: Name: Thread Pool Worker, ID: 9, Priority: Normal, IsBackground: True
* <TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just ran: 2291ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just started running in background: 2291ms , Thread info: Name: Thread Pool Worker, ID: 13, Priority: Normal, IsBackground: True
* <TEST_WARN>: LateSimulationSystemGroup OnCreate just ran: 2291ms
* <TEST_WARN>: LateSimulationSystemGroup OnCreate just started running in background: 2292ms , Thread info: Name: Thread Pool Worker, ID: 14, Priority: Normal, IsBackground: True
* <TEST_WARN>: BeforeSceneLoad just ran: 2302ms
* <TEST_WARN>: Awake just ran: 2302ms
* <TEST_WARN>: BeforeSceneLoad just started running in background: 2303ms , Thread info: Name: Thread Pool Worker, ID: 15, Priority: Normal, IsBackground: True
* <TEST_WARN>: OnEnable just ran: 2303ms
* <TEST_WARN>: Awake just started running in background: 2305ms , Thread info: Name: Thread Pool Worker, ID: 16, Priority: Normal, IsBackground: True
* <TEST_WARN>: OnEnable just started running in background: 2305ms , Thread info: Name: Thread Pool Worker, ID: 17, Priority: Normal, IsBackground: True
* <TEST_WARN>: AfterSceneLoad just ran: 2310ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just ran: 2310ms
* <TEST_WARN>: AfterSceneLoad just started running in background: 2310ms , Thread info: Name: Thread Pool Worker, ID: 18, Priority: Normal, IsBackground: True
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just started running in background: 2310ms , Thread info: Name: Thread Pool Worker, ID: 19, Priority: Normal, IsBackground: True
* <TEST_WARN>: Start just ran: 2843ms
* <TEST_WARN>: Start just started running in background: 2843ms , Thread info: Name: Thread Pool Worker, ID: 20, Priority: Normal, IsBackground: True
* <TEST_WARN>: FixedUpdate just ran: 2844ms
* <TEST_WARN>: FixedUpdate just started running in background: 2844ms , Thread info: Name: Thread Pool Worker, ID: 21, Priority: Normal, IsBackground: True
* <TEST_WARN>: Update just ran: 2848ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just ran: 2849ms
* <TEST_WARN>: NoDecorationSystem OnUpdate just ran: 2850ms
* <TEST_WARN>: LateSimulationSystemGroup OnUpdate just ran: 2853ms
* <TEST_WARN>: LateUpdate just ran: 2853ms
* <TEST_WARN>: Update just started running in background: 3011ms , Thread info: Name: Thread Pool Worker, ID: 22, Priority: Normal, IsBackground: True
* <TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just started running in background: 3511ms , Thread info: Name: Thread Pool Worker, ID: 23, Priority: Normal, IsBackground: True
* <TEST_WARN>: NoDecorationSystem Constructor just finished running in background: 3759ms
* <TEST_WARN>: NoDecorationSystem Static Constructor just finished running in background: 3759ms
* <TEST_WARN>: NoDecorationSystem OnUpdate just started running in background: 3759ms , Thread info: Name: Thread Pool Worker, ID: 4, Priority: Normal, IsBackground: True
* <TEST_WARN>: LateSimulationSystemGroup OnUpdate just started running in background: 3759ms , Thread info: Name: Thread Pool Worker, ID: 7, Priority: Normal, IsBackground: True
* <TEST_WARN>: FixedStepSimulationSystemGroup Static Constructor just finished running in background: 3763ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Constructor just finished running in background: 3763ms
* <TEST_WARN>: LateSimulationSystemGroup Constructor just finished running in background: 3763ms
* <TEST_WARN>: LateUpdate just started running in background: 3763ms , Thread info: Name: Thread Pool Worker, ID: 11, Priority: Normal, IsBackground: True
* <TEST_WARN>: LateSimulationSystemGroup Static Constructor just finished running in background: 3763ms
* <TEST_WARN>: NoDecorationSystem OnCreate just finished running in background: 3772ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just finished running in background: 3791ms
* <TEST_WARN>: LateSimulationSystemGroup OnCreate just finished running in background: 3791ms
* <TEST_WARN>: BeforeSceneLoad just finished running in background: 3802ms
* <TEST_WARN>: Awake just finished running in background: 3805ms
* <TEST_WARN>: OnEnable just finished running in background: 3805ms
* <TEST_WARN>: AfterSceneLoad just finished running in background: 3810ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just finished running in background: 3810ms
* <TEST_WARN>: Start just finished running in background: 4344ms
* <TEST_WARN>: FixedUpdate just finished running in background: 4344ms
* <TEST_WARN>: Update just finished running in background: 4511ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just finished running in background: 5013ms
* <TEST_WARN>: NoDecorationSystem OnUpdate just finished running in background: 5261ms
* <TEST_WARN>: LateSimulationSystemGroup OnUpdate just finished running in background: 5261ms
* <TEST_WARN>: LateUpdate just finished running in background: 5265ms

Unlike Test 2, this test run did not result in any more delays to things happening than what was observed in Test 1.


### Editor results with Domain Reloading enabled:
These were printed after entering Play mode:
* <TEST_WARN>: MainGoScript Static Constructor just ran: 0ms
* <TEST_WARN>: MainGoScript Constructor just ran: 3ms
* <TEST_WARN>: MainGoScript Static Constructor just started running in background: 6ms , Thread info: Name: Thread Pool Worker, ID: 70, Priority: Normal, IsBackground: True
* <TEST_WARN>: MainGoScript Constructor just started running in background: 6ms , Thread info: Name: Thread Pool Worker, ID: 71, Priority: Normal, IsBackground: True
* <TEST_WARN>: MainGoScript Constructor just ran: 1389ms
* <TEST_WARN>: MainGoScript Constructor just started running in background: 1389ms , Thread info: Name: Thread Pool Worker, ID: 81, Priority: Normal, IsBackground: True
* <TEST_WARN>: RuntimeInitializeOnLoadMethods Static Constructor just ran: 1395ms
* <TEST_WARN>: SubsystemRegistration just ran: 1395ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethods Static Constructor just started running in background: 1395ms , Thread info: Name: Thread Pool Worker, ID: 74, Priority: Normal, IsBackground: True
* <TEST_WARN>: AfterAssembliesLoaded just ran: 1395ms
* <TEST_WARN>: SubsystemRegistration just started running in background: 1395ms , Thread info: Name: Thread Pool Worker, ID: 78, Priority: Normal, IsBackground: True
* <TEST_WARN>: BeforeSplashScreen just ran: 1395ms
* <TEST_WARN>: AfterAssembliesLoaded just started running in background: 1395ms , Thread info: Name: Thread Pool Worker, ID: 79, Priority: Normal, IsBackground: True
* <TEST_WARN>: BeforeSplashScreen just started running in background: 1395ms , Thread info: Name: Thread Pool Worker, ID: 77, Priority: Normal, IsBackground: True
* <TEST_WARN>: MainGoScript Static Constructor just finished running in background: 1509ms
* <TEST_WARN>: MainGoScript Constructor just finished running in background: 1509ms
* <TEST_WARN>: NoDecorationSystem Static Constructor just ran: 1520ms
* <TEST_WARN>: NoDecorationSystem Static Constructor just started running in background: 1521ms , Thread info: Name: Thread Pool Worker, ID: 70, Priority: Normal, IsBackground: True
* <TEST_WARN>: NoDecorationSystem Constructor just ran: 1521ms
* <TEST_WARN>: NoDecorationSystem Constructor just started running in background: 1521ms , Thread info: Name: Thread Pool Worker, ID: 71, Priority: Normal, IsBackground: True
* <TEST_WARN>: FixedStepSimulationSystemGroup Static Constructor just ran: 1524ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Constructor just ran: 1524ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Static Constructor just started running in background: 1524ms , Thread info: Name: Thread Pool Worker, ID: 82, Priority: Normal, IsBackground: True
* <TEST_WARN>: LateSimulationSystemGroup Static Constructor just ran: 1525ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Constructor just started running in background: 1525ms , Thread info: Name: Thread Pool Worker, ID: 73, Priority: Normal, IsBackground: True
* <TEST_WARN>: LateSimulationSystemGroup Constructor just ran: 1525ms
* <TEST_WARN>: LateSimulationSystemGroup Static Constructor just started running in background: 1525ms , Thread info: Name: Thread Pool Worker, ID: 84, Priority: Normal, IsBackground: True
* <TEST_WARN>: LateSimulationSystemGroup Constructor just started running in background: 1526ms , Thread info: Name: Thread Pool Worker, ID: 85, Priority: Normal, IsBackground: True
* <TEST_WARN>: NoDecorationSystem OnCreate just ran: 1557ms
* <TEST_WARN>: NoDecorationSystem OnCreate just started running in background: 1557ms , Thread info: Name: Thread Pool Worker, ID: 86, Priority: Normal, IsBackground: True
* <TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just ran: 1586ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just started running in background: 1586ms , Thread info: Name: Thread Pool Worker, ID: 87, Priority: Normal, IsBackground: True
* <TEST_WARN>: LateSimulationSystemGroup OnCreate just ran: 1587ms
* <TEST_WARN>: LateSimulationSystemGroup OnCreate just started running in background: 1587ms , Thread info: Name: Thread Pool Worker, ID: 88, Priority: Normal, IsBackground: True
* <TEST_WARN>: BeforeSceneLoad just ran: 1602ms
* <TEST_WARN>: Awake just ran: 1602ms
* <TEST_WARN>: BeforeSceneLoad just started running in background: 1602ms , Thread info: Name: Thread Pool Worker, ID: 89, Priority: Normal, IsBackground: True
* <TEST_WARN>: OnEnable just ran: 1602ms
* <TEST_WARN>: Awake just started running in background: 1602ms , Thread info: Name: Thread Pool Worker, ID: 90, Priority: Normal, IsBackground: True
* <TEST_WARN>: OnEnable just started running in background: 1602ms , Thread info: Name: Thread Pool Worker, ID: 91, Priority: Normal, IsBackground: True
* <TEST_WARN>: AfterSceneLoad just ran: 1800ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just ran: 1800ms
* <TEST_WARN>: Start just ran: 1835ms
* <TEST_WARN>: FixedUpdate just ran: 1836ms
* <TEST_WARN>: Update just ran: 1839ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just ran: 1841ms
* <TEST_WARN>: NoDecorationSystem OnUpdate just ran: 1843ms
* <TEST_WARN>: LateSimulationSystemGroup OnUpdate just ran: 1848ms
* <TEST_WARN>: LateUpdate just ran: 1848ms
* <TEST_WARN>: AfterSceneLoad just started running in background: 2810ms , Thread info: Name: Thread Pool Worker, ID: 92, Priority: Normal, IsBackground: True
* <TEST_WARN>: MainGoScript Constructor just finished running in background: 2889ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just started running in background: 2889ms , Thread info: Name: Thread Pool Worker, ID: 81, Priority: Normal, IsBackground: True
* <TEST_WARN>: AfterAssembliesLoaded just finished running in background: 2895ms
* <TEST_WARN>: SubsystemRegistration just finished running in background: 2895ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethods Static Constructor just finished running in background: 2895ms
* <TEST_WARN>: BeforeSplashScreen just finished running in background: 2895ms
* <TEST_WARN>: Start just started running in background: 2896ms , Thread info: Name: Thread Pool Worker, ID: 79, Priority: Normal, IsBackground: True
* <TEST_WARN>: FixedUpdate just started running in background: 2896ms , Thread info: Name: Thread Pool Worker, ID: 78, Priority: Normal, IsBackground: True
* <TEST_WARN>: Update just started running in background: 2896ms , Thread info: Name: Thread Pool Worker, ID: 74, Priority: Normal, IsBackground: True
* <TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just started running in background: 2896ms , Thread info: Name: Thread Pool Worker, ID: 77, Priority: Normal, IsBackground: True
* <TEST_WARN>: NoDecorationSystem Static Constructor just finished running in background: 3021ms
* <TEST_WARN>: NoDecorationSystem Constructor just finished running in background: 3021ms
* <TEST_WARN>: NoDecorationSystem OnUpdate just started running in background: 3021ms , Thread info: Name: Thread Pool Worker, ID: 70, Priority: Normal, IsBackground: True
* <TEST_WARN>: LateSimulationSystemGroup OnUpdate just started running in background: 3021ms , Thread info: Name: Thread Pool Worker, ID: 71, Priority: Normal, IsBackground: True
* <TEST_WARN>: FixedStepSimulationSystemGroup Static Constructor just finished running in background: 3026ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Constructor just finished running in background: 3026ms
* <TEST_WARN>: LateUpdate just started running in background: 3026ms , Thread info: Name: Thread Pool Worker, ID: 82, Priority: Normal, IsBackground: True
* <TEST_WARN>: LateSimulationSystemGroup Constructor just finished running in background: 3027ms
* <TEST_WARN>: LateSimulationSystemGroup Static Constructor just finished running in background: 3027ms
* <TEST_WARN>: NoDecorationSystem OnCreate just finished running in background: 3059ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just finished running in background: 3087ms
* <TEST_WARN>: LateSimulationSystemGroup OnCreate just finished running in background: 3088ms
* <TEST_WARN>: BeforeSceneLoad just finished running in background: 3102ms
* <TEST_WARN>: Awake just finished running in background: 3103ms
* <TEST_WARN>: OnEnable just finished running in background: 3103ms
* <TEST_WARN>: AfterSceneLoad just finished running in background: 4312ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just finished running in background: 4391ms
* <TEST_WARN>: Update just finished running in background: 4397ms
* <TEST_WARN>: Start just finished running in background: 4397ms
* <TEST_WARN>: FixedUpdate just finished running in background: 4397ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just finished running in background: 4397ms
* <TEST_WARN>: LateSimulationSystemGroup OnUpdate just finished running in background: 4521ms
* <TEST_WARN>: NoDecorationSystem OnUpdate just finished running in background: 4521ms
* <TEST_WARN>: LateUpdate just finished running in background: 4526ms


Finally, these messages were printed after exiting Play Mode:
* <TEST_WARN>: MainGoScript Constructor just ran: 11537ms
* <TEST_WARN>: MainGoScript Constructor just started running in background: 11537ms , Thread info: Name: Thread Pool Worker, ID: 85, Priority: Normal, IsBackground: True
* <TEST_WARN>: MainGoScript Constructor just finished running in background: 13037ms

This time, the Editor enters and exits Play Mode at pretty much the same speed as in Test 1.


### Editor results with Domain Reloading disabled:
With Domain Reloading disabled, things changed somewhat.

Messages similar to the following were printed after entering Play mode for the first time (after launching the Editor or disabling Domain Reloading):
* <TEST_WARN>: MainGoScript Constructor just ran: 260389ms
* <TEST_WARN>: MainGoScript Constructor just started running in background: 260389ms , Thread info: Name: Thread Pool Worker, ID: 97, Priority: Normal, IsBackground: True
* <TEST_WARN>: SubsystemRegistration just ran: 260390ms
* <TEST_WARN>: AfterAssembliesLoaded just ran: 260390ms
* <TEST_WARN>: SubsystemRegistration just started running in background: 260390ms , Thread info: Name: Thread Pool Worker, ID: 96, Priority: Normal, IsBackground: True
* <TEST_WARN>: BeforeSplashScreen just ran: 260390ms
* <TEST_WARN>: AfterAssembliesLoaded just started running in background: 260390ms , Thread info: Name: Thread Pool Worker, ID: 99, Priority: Normal, IsBackground: True
* <TEST_WARN>: BeforeSplashScreen just started running in background: 260391ms , Thread info: Name: Thread Pool Worker, ID: 100, Priority: Normal, IsBackground: True
* <TEST_WARN>: NoDecorationSystem Constructor just ran: 260391ms
* <TEST_WARN>: NoDecorationSystem Constructor just started running in background: 260392ms , Thread info: Name: Thread Pool Worker, ID: 101, Priority: Normal, IsBackground: True
* <TEST_WARN>: FixedStepSimulationSystemGroup Constructor just ran: 260392ms
* <TEST_WARN>: LateSimulationSystemGroup Constructor just ran: 260392ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Constructor just started running in background: 260392ms , Thread info: Name: Thread Pool Worker, ID: 102, Priority: Normal, IsBackground: True
* <TEST_WARN>: LateSimulationSystemGroup Constructor just started running in background: 260392ms , Thread info: Name: Thread Pool Worker, ID: 103, Priority: Normal, IsBackground: True
* <TEST_WARN>: NoDecorationSystem OnCreate just ran: 260393ms
* <TEST_WARN>: NoDecorationSystem OnCreate just started running in background: 260393ms , Thread info: Name: Thread Pool Worker, ID: 104, Priority: Normal, IsBackground: True
* <TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just ran: 260396ms
* <TEST_WARN>: LateSimulationSystemGroup OnCreate just ran: 260396ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just started running in background: 260396ms , Thread info: Name: Thread Pool Worker, ID: 105, Priority: Normal, IsBackground: True
* <TEST_WARN>: LateSimulationSystemGroup OnCreate just started running in background: 260396ms , Thread info: Name: Thread Pool Worker, ID: 106, Priority: Normal, IsBackground: True
* <TEST_WARN>: BeforeSceneLoad just ran: 260396ms
* <TEST_WARN>: BeforeSceneLoad just started running in background: 260397ms , Thread info: Name: Thread Pool Worker, ID: 107, Priority: Normal, IsBackground: True
* <TEST_WARN>: Awake just ran: 260397ms
* <TEST_WARN>: OnEnable just ran: 260397ms
* <TEST_WARN>: Awake just started running in background: 260397ms , Thread info: Name: Thread Pool Worker, ID: 108, Priority: Normal, IsBackground: True
* <TEST_WARN>: AfterSceneLoad just ran: 260566ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just ran: 260566ms
* <TEST_WARN>: Start just ran: 260566ms
* <TEST_WARN>: FixedUpdate just ran: 260567ms
* <TEST_WARN>: Update just ran: 260567ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just ran: 260567ms
* <TEST_WARN>: NoDecorationSystem OnUpdate just ran: 260567ms
* <TEST_WARN>: LateSimulationSystemGroup OnUpdate just ran: 260567ms
* <TEST_WARN>: LateUpdate just ran: 260567ms
* <TEST_WARN>: OnEnable just started running in background: 261732ms , Thread info: Name: Thread Pool Worker, ID: 109, Priority: Normal, IsBackground: True
* <TEST_WARN>: AfterSceneLoad just started running in background: 261732ms , Thread info: Name: Thread Pool Worker, ID: 110, Priority: Normal, IsBackground: True
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just started running in background: 261732ms , Thread info: Name: Thread Pool Worker, ID: 111, Priority: Normal, IsBackground: True
* <TEST_WARN>: Start just started running in background: 261733ms , Thread info: Name: Thread Pool Worker, ID: 112, Priority: Normal, IsBackground: True
* <TEST_WARN>: FixedUpdate just started running in background: 261733ms , Thread info: Name: Thread Pool Worker, ID: 113, Priority: Normal, IsBackground: True
* <TEST_WARN>: Update just started running in background: 261733ms , Thread info: Name: Thread Pool Worker, ID: 114, Priority: Normal, IsBackground: True
* <TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just started running in background: 261733ms , Thread info: Name: Thread Pool Worker, ID: 115, Priority: Normal, IsBackground: True
* <TEST_WARN>: SubsystemRegistration just finished running in background: 261890ms
* <TEST_WARN>: MainGoScript Constructor just finished running in background: 261890ms
* <TEST_WARN>: NoDecorationSystem OnUpdate just started running in background: 261890ms , Thread info: Name: Thread Pool Worker, ID: 96, Priority: Normal, IsBackground: True
* <TEST_WARN>: LateSimulationSystemGroup OnUpdate just started running in background: 261890ms , Thread info: Name: Thread Pool Worker, ID: 97, Priority: Normal, IsBackground: True
* <TEST_WARN>: BeforeSplashScreen just finished running in background: 261891ms
* <TEST_WARN>: AfterAssembliesLoaded just finished running in background: 261891ms
* <TEST_WARN>: LateUpdate just started running in background: 261891ms , Thread info: Name: Thread Pool Worker, ID: 100, Priority: Normal, IsBackground: True
* <TEST_WARN>: NoDecorationSystem Constructor just finished running in background: 261892ms
* <TEST_WARN>: NoDecorationSystem OnCreate just finished running in background: 261893ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Constructor just finished running in background: 261893ms
* <TEST_WARN>: LateSimulationSystemGroup Constructor just finished running in background: 261893ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just finished running in background: 261897ms
* <TEST_WARN>: LateSimulationSystemGroup OnCreate just finished running in background: 261898ms
* <TEST_WARN>: Awake just finished running in background: 261898ms
* <TEST_WARN>: BeforeSceneLoad just finished running in background: 261898ms
* <TEST_WARN>: OnEnable just finished running in background: 263232ms
* <TEST_WARN>: Update just finished running in background: 263233ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just finished running in background: 263233ms
* <TEST_WARN>: Start just finished running in background: 263233ms
* <TEST_WARN>: FixedUpdate just finished running in background: 263233ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just finished running in background: 263233ms
* <TEST_WARN>: AfterSceneLoad just finished running in background: 263233ms
* <TEST_WARN>: NoDecorationSystem OnUpdate just finished running in background: 263390ms
* <TEST_WARN>: LateSimulationSystemGroup OnUpdate just finished running in background: 263390ms
* <TEST_WARN>: LateUpdate just finished running in background: 263391ms


Finally, this message was printed after exiting Play Mode:
* <TEST_WARN>: MainGoScript Constructor just ran: 275789ms
* <TEST_WARN>: MainGoScript Constructor just started running in background: 275789ms , Thread info: Name: Thread Pool Worker, ID: 104, Priority: Normal, IsBackground: True
* <TEST_WARN>: MainGoScript Constructor just finished running in background: 277290ms


Subsequent Play Mode runs without restarting the Editor gave results similar to the following:
* <TEST_WARN>: MainGoScript Constructor just ran: 2033721ms
* <TEST_WARN>: MainGoScript Constructor just started running in background: 2033721ms , Thread info: Name: Thread Pool Worker, ID: 119, Priority: Normal, IsBackground: True
* <TEST_WARN>: SubsystemRegistration just ran: 2033722ms
* <TEST_WARN>: AfterAssembliesLoaded just ran: 2033722ms
* <TEST_WARN>: SubsystemRegistration just started running in background: 2033722ms , Thread info: Name: Thread Pool Worker, ID: 120, Priority: Normal, IsBackground: True
* <TEST_WARN>: AfterAssembliesLoaded just started running in background: 2033722ms , Thread info: Name: Thread Pool Worker, ID: 121, Priority: Normal, IsBackground: True
* <TEST_WARN>: BeforeSplashScreen just ran: 2033722ms
* <TEST_WARN>: BeforeSplashScreen just started running in background: 2033722ms , Thread info: Name: Thread Pool Worker, ID: 122, Priority: Normal, IsBackground: True
* <TEST_WARN>: NoDecorationSystem Constructor just ran: 2033723ms
* <TEST_WARN>: NoDecorationSystem Constructor just started running in background: 2033723ms , Thread info: Name: Thread Pool Worker, ID: 123, Priority: Normal, IsBackground: True
* <TEST_WARN>: FixedStepSimulationSystemGroup Constructor just ran: 2033724ms
* <TEST_WARN>: LateSimulationSystemGroup Constructor just ran: 2033724ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Constructor just started running in background: 2033724ms , Thread info: Name: Thread Pool Worker, ID: 124, Priority: Normal, IsBackground: True
* <TEST_WARN>: LateSimulationSystemGroup Constructor just started running in background: 2033724ms , Thread info: Name: Thread Pool Worker, ID: 125, Priority: Normal, IsBackground: True
* <TEST_WARN>: NoDecorationSystem OnCreate just ran: 2033724ms
* <TEST_WARN>: NoDecorationSystem OnCreate just started running in background: 2033725ms , Thread info: Name: Thread Pool Worker, ID: 126, Priority: Normal, IsBackground: True
* <TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just ran: 2033728ms
* <TEST_WARN>: LateSimulationSystemGroup OnCreate just ran: 2033728ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just started running in background: 2033728ms , Thread info: Name: Thread Pool Worker, ID: 127, Priority: Normal, IsBackground: True
* <TEST_WARN>: LateSimulationSystemGroup OnCreate just started running in background: 2033728ms , Thread info: Name: Thread Pool Worker, ID: 128, Priority: Normal, IsBackground: True
* <TEST_WARN>: BeforeSceneLoad just ran: 2033728ms
* <TEST_WARN>: Awake just ran: 2033728ms
* <TEST_WARN>: OnEnable just ran: 2033728ms
* <TEST_WARN>: AfterSceneLoad just ran: 2033903ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just ran: 2033903ms
* <TEST_WARN>: Start just ran: 2033904ms
* <TEST_WARN>: FixedUpdate just ran: 2033904ms
* <TEST_WARN>: Update just ran: 2033904ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just ran: 2033904ms
* <TEST_WARN>: NoDecorationSystem OnUpdate just ran: 2033904ms
* <TEST_WARN>: LateSimulationSystemGroup OnUpdate just ran: 2033904ms
* <TEST_WARN>: LateUpdate just ran: 2033904ms
* <TEST_WARN>: BeforeSceneLoad just started running in background: 2034723ms , Thread info: Name: Thread Pool Worker, ID: 129, Priority: Normal, IsBackground: True
* <TEST_WARN>: Awake just started running in background: 2034723ms , Thread info: Name: Thread Pool Worker, ID: 130, Priority: Normal, IsBackground: True
* <TEST_WARN>: OnEnable just started running in background: 2034723ms , Thread info: Name: Thread Pool Worker, ID: 131, Priority: Normal, IsBackground: True
* <TEST_WARN>: AfterSceneLoad just started running in background: 2034724ms , Thread info: Name: Thread Pool Worker, ID: 132, Priority: Normal, IsBackground: True
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just started running in background: 2034724ms , Thread info: Name: Thread Pool Worker, ID: 133, Priority: Normal, IsBackground: True
* <TEST_WARN>: Start just started running in background: 2034724ms , Thread info: Name: Thread Pool Worker, ID: 134, Priority: Normal, IsBackground: True
* <TEST_WARN>: FixedUpdate just started running in background: 2034724ms , Thread info: Name: Thread Pool Worker, ID: 135, Priority: Normal, IsBackground: True
* <TEST_WARN>: Update just started running in background: 2034724ms , Thread info: Name: Thread Pool Worker, ID: 136, Priority: Normal, IsBackground: True
* <TEST_WARN>: MainGoScript Constructor just finished running in background: 2035222ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just started running in background: 2035222ms , Thread info: Name: Thread Pool Worker, ID: 119, Priority: Normal, IsBackground: True
* <TEST_WARN>: BeforeSplashScreen just finished running in background: 2035223ms
* <TEST_WARN>: SubsystemRegistration just finished running in background: 2035223ms
* <TEST_WARN>: AfterAssembliesLoaded just finished running in background: 2035223ms
* <TEST_WARN>: NoDecorationSystem OnUpdate just started running in background: 2035223ms , Thread info: Name: Thread Pool Worker, ID: 122, Priority: Normal, IsBackground: True
* <TEST_WARN>: LateSimulationSystemGroup OnUpdate just started running in background: 2035223ms , Thread info: Name: Thread Pool Worker, ID: 120, Priority: Normal, IsBackground: True
* <TEST_WARN>: LateUpdate just started running in background: 2035223ms , Thread info: Name: Thread Pool Worker, ID: 121, Priority: Normal, IsBackground: True
* <TEST_WARN>: NoDecorationSystem Constructor just finished running in background: 2035224ms
* <TEST_WARN>: FixedStepSimulationSystemGroup Constructor just finished running in background: 2035224ms
* <TEST_WARN>: LateSimulationSystemGroup Constructor just finished running in background: 2035225ms
* <TEST_WARN>: NoDecorationSystem OnCreate just finished running in background: 2035225ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just finished running in background: 2035229ms
* <TEST_WARN>: LateSimulationSystemGroup OnCreate just finished running in background: 2035229ms
* <TEST_WARN>: Update just finished running in background: 2036225ms
* <TEST_WARN>: FixedUpdate just finished running in background: 2036225ms
* <TEST_WARN>: Awake just finished running in background: 2036225ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just finished running in background: 2036225ms
* <TEST_WARN>: BeforeSceneLoad just finished running in background: 2036225ms
* <TEST_WARN>: AfterSceneLoad just finished running in background: 2036225ms
* <TEST_WARN>: Start just finished running in background: 2036225ms
* <TEST_WARN>: OnEnable just finished running in background: 2036225ms
* <TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just finished running in background: 2036722ms
* <TEST_WARN>: LateUpdate just finished running in background: 2036724ms
* <TEST_WARN>: LateSimulationSystemGroup OnUpdate just finished running in background: 2036724ms
* <TEST_WARN>: NoDecorationSystem OnUpdate just finished running in background: 2036724ms
* <TEST_WARN>: MainGoScript Constructor just ran: 2040730ms
* <TEST_WARN>: MainGoScript Constructor just started running in background: 2040730ms , Thread info: Name: Thread Pool Worker, ID: 127, Priority: Normal, IsBackground: True
* <TEST_WARN>: MainGoScript Constructor just finished running in background: 2042230ms


# Interpretation of results
## Test 1
Unity executes methods in the following order:
| Player                                                             | Editor - DR enabled                                                | Editor - DR disabled                                                      |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
|                                                                    | MonoBehaviour - Static Constructor                                 |  |
|                                                                    | MonoBehaviour - Instance Constructor (twice)                       | MonoBehaviour - Instance Constructor                               |
| RuntimeInitializeOnLoad - Static Constructor                       | RuntimeInitializeOnLoad - Static Constructor                       | RuntimeInitializeOnLoad - Static Constructor (initial Play only)   |
| RuntimeInitializeOnLoad - SubsystemRegistration                    | RuntimeInitializeOnLoad - SubsystemRegistration                    | RuntimeInitializeOnLoad - SubsystemRegistration                    |
| RuntimeInitializeOnLoad - AfterAssembliesLoaded                    | RuntimeInitializeOnLoad - AfterAssembliesLoaded                    | RuntimeInitializeOnLoad - AfterAssembliesLoaded                    |
| RuntimeInitializeOnLoad - BeforeSplashScreen                       | RuntimeInitializeOnLoad - BeforeSplashScreen                       | RuntimeInitializeOnLoad - BeforeSplashScreen                       |
| MonoBehaviour - Static Constructor                                 |  |  |
| MonoBehaviour - Instance Constructor                               |  |  |
| SystemBase - SimulationSystemGroup - Static Constructor            | SystemBase - SimulationSystemGroup - Static Constructor            | SystemBase - SimulationSystemGroup - Static Constructor (initial Play only) |
| SystemBase - SimulationSystemGroup - Instance Constructor          | SystemBase - SimulationSystemGroup - Instance Constructor          | SystemBase - SimulationSystemGroup - Instance Constructor          |
| SystemBase - FixedStepSimulationSystemGroup - Static Constructor   | SystemBase - FixedStepSimulationSystemGroup - Static Constructor   | SystemBase - FixedStepSimulationSystemGroup - Static Constructor (initial Play only) |
| SystemBase - FixedStepSimulationSystemGroup - Instance Constructor | SystemBase - FixedStepSimulationSystemGroup - Instance Constructor | SystemBase - FixedStepSimulationSystemGroup - Instance Constructor |
| SystemBase - LateSimulationSystemGroup - Static Constructor        | SystemBase - LateSimulationSystemGroup - Static Constructor        | SystemBase - LateSimulationSystemGroup - Static Constructor (initial Play only) |
| SystemBase - LateSimulationSystemGroup - Instance Constructor      | SystemBase - LateSimulationSystemGroup - Instance Constructor      | SystemBase - LateSimulationSystemGroup - Instance Constructor      |
| SystemBase - SimulationSystemGroup - OnCreate                      | SystemBase - SimulationSystemGroup - OnCreate                      | SystemBase - SimulationSystemGroup - OnCreate                      |
| SystemBase - FixedStepSimulationSystemGroup - OnCreate             | SystemBase - FixedStepSimulationSystemGroup - OnCreate             | SystemBase - FixedStepSimulationSystemGroup - OnCreate             |
| SystemBase - LateSimulationSystemGroup - OnCreate                  | SystemBase - LateSimulationSystemGroup - OnCreate                  | SystemBase - LateSimulationSystemGroup - OnCreate                  |
| RuntimeInitializeOnLoad - BeforeSceneLoad                          | RuntimeInitializeOnLoad - BeforeSceneLoad                          | RuntimeInitializeOnLoad - BeforeSceneLoad                          |
| MonoBehaviour - Awake                                              | MonoBehaviour - Awake                                              | MonoBehaviour - Awake                                              |
| MonoBehaviour - OnEnable                                           | MonoBehaviour - OnEnable                                           | MonoBehaviour - OnEnable                                           |
| RuntimeInitializeOnLoad - AfterSceneLoad                           | RuntimeInitializeOnLoad - AfterSceneLoad                           | RuntimeInitializeOnLoad - AfterSceneLoad                           |
| RuntimeInitializeOnLoad - Default RuntimeInitializeLoadType        | RuntimeInitializeOnLoad - Default RuntimeInitializeLoadType        | RuntimeInitializeOnLoad - Default RuntimeInitializeLoadType        |
| MonoBehaviour - Start                                              | MonoBehaviour - Start                                              | MonoBehaviour - Start                                              |
| MonoBehaviour - FixedUpdate                                        | MonoBehaviour - FixedUpdate                                        | MonoBehaviour - FixedUpdate                                        |
| MonoBehaviour - Update                                             | MonoBehaviour - Update                                             | MonoBehaviour - Update                                             |
| SystemBase - FixedStepSimulationSystemGroup - OnUpdate             | SystemBase - FixedStepSimulationSystemGroup - OnUpdate             | SystemBase - FixedStepSimulationSystemGroup - OnUpdate             |
| SystemBase - SimulationSystemGroup - OnUpdate                      | SystemBase - SimulationSystemGroup - OnUpdate                      | SystemBase - SimulationSystemGroup - OnUpdate                      |
| SystemBase - LateSimulationSystemGroup - OnUpdate                  | SystemBase - LateSimulationSystemGroup - OnUpdate                  | SystemBase - LateSimulationSystemGroup - OnUpdate                  |
| MonoBehaviour - LateUpdate                                         | MonoBehaviour - LateUpdate                                         | MonoBehaviour - LateUpdate                                         |

The order of Method execution is mostly the same across the Build version and two Editor configurations. The main difference is that the Build version runs the Constructors of MonoBehaviour scripts in the initial scene after Methods with the _RuntimeInitializeOnLoad - BeforeSplashScreen_ Attribute attached, whereas the Editor runs these Constructors before any RuntimeInitializeOnLoad Method. The Editor with Domain Reloading enabled also appears to execute these Instance Constructors twice.

The other difference is that the Editor with Domain Reloading disabled only executes any script's Static Constructor once during the program's lifetime, unless a script gets recompiled. This makes sense considering [Unity's documentation on the Domain Reloading setting](https://docs.unity3d.com/Manual/DomainReloading.html). If static Fields and Events aren't reset to their default state on entering Play Mode, it naturally follows that static Constructors won't be executed either.

Next, it is apparent that all of these Methods are executed sequentially, and in the same sequence each time. Additionally, the Build version has a large gap in time of approximately 2.2s between the MonoBehaviour Constructors executing, and the SystemBase Constructors executing. Since the Splash Screen takes around this long to play out, this indicates that the six Methods that execute in the first 100ms of the StopWatch starting run regardless of the Splash Screen blocking script execution. Everything else has to wait until after the Splash Screen is finished to have their turns. 


## Test 2
This test further demonstrates that each method call is sequential. The 1.5s delay in each Method caused the rest of the engine to stall until complete. The main curiosity is that the Constructors for the MonoBehaviour scripts for all GameObjects in the initial Scene are executed in a separate thread from Main (#4 vs #1). However, the Main thread still waits for these Constructors to finish executing before proceeding.

The Splash Screen's lockup appears to indicate that it is created in between two of the Method calls, and that the logic for displaying it simply chooses which frame to draw based on how much time has passed since starting. My guess is that the Splash Screen is created in between Unity running the _RuntimeInitializeOnLoad - BeforeSplashScreen_ event, and running the Constructors for the MonoBehaviour scripts for all GameObjects in the initial Scene.


## Test 3
Perhaps to no ones' surprise, running the long running code of Test 2 in separate threads from Unity's Main thread prevents the slowdowns and stalls observed in Test 2


# Conclusions and Recommendations
I am licensing all code on this wiki page under the [CC0](https://creativecommons.org/share-your-work/public-domain/cc0/), which effectively means that you can do whatever you want with it. 

## Best balance solution
My recommendation, from the data gathered for this report, is to use a static method with the RuntimeInitializeOnLoadMethod attribute attached to it. This attribute should also be declared with the BeforeSplashScreen argument, as can be seen in the code block below. This, in my opinion, gives the best balance between running your code behind the splash screen, and giving Unity enough time to get itself setup for your game to run.
```c#
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSplashScreen)]
    private static void Init()
    {
        // Your code goes here.
    }
```

## As early as possible
If you have to have your code run as soon as possible after your game starts running, this suggestion becomes complicated. In the Build version, the soonest you can have code run is by placing it in either a static Method with the _RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)_ Attribute attached, or in the Static Constructor of a script which has such a Method present. In the Editor version, the static and instance Constructors for GameObjects in the scene execute before a Method set up with that Attribute. However, the static Constructor is not executed reliably if Domain Reloading is disabled, and the instance Constructor is executed twice if Domain Reloading is enabled, the first being while the Editor is not ready for game code to run (in my opinion).

As a result, I recommend sticking to the SubsystemRegistration RuntimeInitializeOnLoadMethod Attribute, like so:
```c#
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
    private static void Init()
    {
        // Your code goes here.
    }
```

## Addendum for long running code
Keep in mind that both of these methods will block the main thread until they finish. Because of this, if your code takes more around 200 milliseconds to run, it is best to have your chosen method execute your early running code in a background thread. This does mean that you won't have access to much of Unity's API. This could be solved by having your chosen method also execute a properly setup Async or Coroutine method that your background thread will pass Unity related work into. Jobs might be an option too, but this may also rely on the SystemBase code being initialised (which doesn't happen until after the splash screen).

An example of how you might be able to set things up would be like so:
```c#
public class MainGoScript : MonoBehaviour
{
    private static bool _initInBackgroundComplete;
    private static MainGoScript _instance;

    private ConcurrentQueue<object> _unityWork = new();

    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
    private static void Init()
    {
        ThreadPool.QueueUserWorkItem(InitBackground);

        GameObject mainGo = GameObject.FindWithTag("MainGoTag");
        _instance = mainGo.GetComponent<MainGoScript>();
        
        _instance.BeginCoroutineCode();
    }
    
    private static void InitBackground(object stateInfo)
    {
        // Your background code goes here.

        _instance._unityWork.Enqueue(/* Add work to be done in the Coroutine here */);
        _initInBackgroundComplete = true;
    }

    private void BeginCoroutineCode()
    {
        StartCoroutine(CoroutineCode());
    }

    private IEnumerator CoroutineCode()
    {
        while (true)
        {
            if (_initInBackgroundComplete)
                yield break;

            if (_unityWork.IsEmpty)
                yield return null;

            object work;
            if (!_unityWork.TryDequeue(out work))
                yield return null;
            
            // Your unthreadable Unity code goes here.
        }
    }
}
```


# Testing code
I am licensing all code on this wiki page under the [CC0](https://creativecommons.org/share-your-work/public-domain/cc0/), which effectively means that you can do whatever you want with it. 

## Test 1 scripts
```c#
public class MainGoScript : MonoBehaviour
{
    private bool _updateRun;
    private bool _fixedUpdateRun;
    private bool _lateUpdateRun;

    public MainGoScript()
    {
        UtilsScript.PrintFormattedMsgToConsole("MainGoScript Constructor");
    }
    
    static MainGoScript()
    {
        UtilsScript.PrintFormattedMsgToConsole("MainGoScript Static Constructor");
    }
    
    private void Awake()
    {
        UtilsScript.PrintFormattedMsgToConsole("Awake");
    }

    private void Start()
    {
        UtilsScript.PrintFormattedMsgToConsole("Start");
    }

    private void OnEnable()
    {
        UtilsScript.PrintFormattedMsgToConsole("OnEnable");
    }

    private void Update()
    {
        if (!_updateRun)
        {
            UtilsScript.PrintFormattedMsgToConsole("Update");
            _updateRun = true;
        }
    }

    private void FixedUpdate()
    {
        if (!_fixedUpdateRun)
        {
            UtilsScript.PrintFormattedMsgToConsole("FixedUpdate");
            _fixedUpdateRun = true;
        }
    }

    private void LateUpdate()
    {
        if (!_lateUpdateRun)
        {
            UtilsScript.PrintFormattedMsgToConsole("LateUpdate");
            _lateUpdateRun = true;
        }
    }
}

//[UpdateInGroup(typeof(SimulationSystemGroup))]    // Systems run in the SimulationSystemGroup by default, from what I've read.
public partial class NoDecorationSystem : SystemBase
{
    private bool _updateRun;
    
    public NoDecorationSystem()
    {
        UtilsScript.PrintFormattedMsgToConsole("NoDecorationSystem Constructor");
    }
    
    static NoDecorationSystem()
    {
        UtilsScript.PrintFormattedMsgToConsole("NoDecorationSystem Static Constructor");
    }
    
    protected override void OnCreate()
    {
        UtilsScript.PrintFormattedMsgToConsole("NoDecorationSystem OnCreate");
    }
    
    protected override void OnUpdate()
    {
        if (_updateRun)
            return;
        
        UtilsScript.PrintFormattedMsgToConsole("NoDecorationSystem OnUpdate");
        _updateRun = true;
    }
}

[UpdateInGroup(typeof(FixedStepSimulationSystemGroup))]
public partial class FixedStepSimulationSystemGroupSystem : SystemBase
{
    private bool _updateRun;

    public FixedStepSimulationSystemGroupSystem()
    {
        UtilsScript.PrintFormattedMsgToConsole("FixedStepSimulationSystemGroup Constructor");
    }
    
    static FixedStepSimulationSystemGroupSystem()
    {
        UtilsScript.PrintFormattedMsgToConsole("FixedStepSimulationSystemGroup Static Constructor");
    }
    
    protected override void OnCreate()
    {
        UtilsScript.PrintFormattedMsgToConsole("FixedStepSimulationSystemGroup OnCreate");
    }
    
    protected override void OnUpdate()
    {
        if (_updateRun)
            return;
        
        UtilsScript.PrintFormattedMsgToConsole("FixedStepSimulationSystemGroup OnUpdate");
        _updateRun = true;
    }
}

[UpdateInGroup(typeof(LateSimulationSystemGroup))]
public partial class LateSimulationSystemGroupSystem : SystemBase
{
    private bool _updateRun;

    public LateSimulationSystemGroupSystem()
    {
        UtilsScript.PrintFormattedMsgToConsole("LateSimulationSystemGroup Constructor");
    }
    
    static LateSimulationSystemGroupSystem()
    {
        UtilsScript.PrintFormattedMsgToConsole("LateSimulationSystemGroup Static Constructor");
    }
    
    protected override void OnCreate()
    {
        UtilsScript.PrintFormattedMsgToConsole("LateSimulationSystemGroup OnCreate");
    }
    
    protected override void OnUpdate()
    {
        if (_updateRun)
            return;
        
        UtilsScript.PrintFormattedMsgToConsole("LateSimulationSystemGroup OnUpdate");
        _updateRun = true;
    }
}

public static class RuntimeInitializeOnLoadMethods
{
	static RuntimeInitializeOnLoadMethods()
	{
		UtilsScript.PrintFormattedMsgToConsole("RuntimeInitializeOnLoadMethods Static Constructor");
	}
    
	[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
	private static void SubSystemRegistration()
	{
		UtilsScript.PrintFormattedMsgToConsole("SubsystemRegistration");
	}
    
	[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterAssembliesLoaded)]
	private static void AfterAssembliesLoaded()
	{
		UtilsScript.PrintFormattedMsgToConsole("AfterAssembliesLoaded");
	}
    
	[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSplashScreen)]
	private static void BeforeSplashScreen()
	{
		UtilsScript.PrintFormattedMsgToConsole("BeforeSplashScreen");
	}
    
	[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
	private static void BeforeSceneLoad()
	{
		UtilsScript.PrintFormattedMsgToConsole("BeforeSceneLoad");
	}
    
	[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterSceneLoad)]
	private static void AfterSceneLoad()
	{
		UtilsScript.PrintFormattedMsgToConsole("AfterSceneLoad");
	}
    
	[RuntimeInitializeOnLoadMethod]
	private static void RuntimeInitializeOnLoadMethodDefault()
	{
		UtilsScript.PrintFormattedMsgToConsole("RuntimeInitializeOnLoadMethodDefault");
	}
}

public class UtilsScript : MonoBehaviour
{
    private static readonly Stopwatch Stopwatch = Stopwatch.StartNew();

    public static void PrintFormattedMsgToConsole(string methodIdentifier)
    {
        Debug.LogWarning($"<TEST_WARN>: {methodIdentifier} just ran: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
}
```

## Test 2 scripts
```c#
public class MainGoScript : MonoBehaviour
{
    private bool _updateRun;
    private bool _fixedUpdateRun;
    private bool _lateUpdateRun;

    public MainGoScript()
    {
        UtilsScript.PrintFormattedMsgsToConsoleAndWait("MainGoScript Constructor");
    }
    
    static MainGoScript()
    {
        UtilsScript.PrintFormattedMsgsToConsoleAndWait("MainGoScript Static Constructor");
    }
    
    private void Awake()
    {
        UtilsScript.PrintFormattedMsgsToConsoleAndWait("Awake");
    }

    private void Start()
    {
        UtilsScript.PrintFormattedMsgsToConsoleAndWait("Start");
    }

    private void OnEnable()
    {
        UtilsScript.PrintFormattedMsgsToConsoleAndWait("OnEnable");
    }

    private void Update()
    {
        if (!_updateRun)
        {
            UtilsScript.PrintFormattedMsgsToConsoleAndWait("Update");
            _updateRun = true;
        }
    }

    private void FixedUpdate()
    {
        if (!_fixedUpdateRun)
        {
            UtilsScript.PrintFormattedMsgsToConsoleAndWait("FixedUpdate");
            _fixedUpdateRun = true;
        }
    }

    private void LateUpdate()
    {
        if (!_lateUpdateRun)
        {
            UtilsScript.PrintFormattedMsgsToConsoleAndWait("LateUpdate");
            _lateUpdateRun = true;
        }
    }
}

//[UpdateInGroup(typeof(SimulationSystemGroup))]    // Systems run in the SimulationSystemGroup by default, from what I've read.
public partial class NoDecorationSystem : SystemBase
{
    private bool _updateRun;
    
    public NoDecorationSystem()
    {
        UtilsScript.PrintFormattedMsgsToConsoleAndWait("NoDecorationSystem Constructor");
    }
    
    static NoDecorationSystem()
    {
        UtilsScript.PrintFormattedMsgsToConsoleAndWait("NoDecorationSystem Static Constructor");
    }
    
    protected override void OnCreate()
    {
        UtilsScript.PrintFormattedMsgsToConsoleAndWait("NoDecorationSystem OnCreate");
    }
    
    protected override void OnUpdate()
    {
        if (_updateRun)
            return;
        
        UtilsScript.PrintFormattedMsgsToConsoleAndWait("NoDecorationSystem OnUpdate");
        _updateRun = true;
    }
}

[UpdateInGroup(typeof(FixedStepSimulationSystemGroup))]
public partial class FixedStepSimulationSystemGroupSystem : SystemBase
{
    private bool _updateRun;

    public FixedStepSimulationSystemGroupSystem()
    {
        UtilsScript.PrintFormattedMsgsToConsoleAndWait("FixedStepSimulationSystemGroup Constructor");
    }
    
    static FixedStepSimulationSystemGroupSystem()
    {
        UtilsScript.PrintFormattedMsgsToConsoleAndWait("FixedStepSimulationSystemGroup Static Constructor");
    }
    
    protected override void OnCreate()
    {
        UtilsScript.PrintFormattedMsgsToConsoleAndWait("FixedStepSimulationSystemGroup OnCreate");
    }
    
    protected override void OnUpdate()
    {
        if (_updateRun)
            return;
        
        UtilsScript.PrintFormattedMsgsToConsoleAndWait("FixedStepSimulationSystemGroup OnUpdate");
        _updateRun = true;
    }
}

[UpdateInGroup(typeof(LateSimulationSystemGroup))]
public partial class LateSimulationSystemGroupSystem : SystemBase
{
    private bool _updateRun;

    public LateSimulationSystemGroupSystem()
    {
        UtilsScript.PrintFormattedMsgsToConsoleAndWait("LateSimulationSystemGroup Constructor");
    }
    
    static LateSimulationSystemGroupSystem()
    {
        UtilsScript.PrintFormattedMsgsToConsoleAndWait("LateSimulationSystemGroup Static Constructor");
    }
    
    protected override void OnCreate()
    {
        UtilsScript.PrintFormattedMsgsToConsoleAndWait("LateSimulationSystemGroup OnCreate");
    }
    
    protected override void OnUpdate()
    {
        if (_updateRun)
            return;
        
        UtilsScript.PrintFormattedMsgsToConsoleAndWait("LateSimulationSystemGroup OnUpdate");
        _updateRun = true;
    }
}

public static class RuntimeInitializeOnLoadMethods
{
	static RuntimeInitializeOnLoadMethods()
	{
		UtilsScript.PrintFormattedMsgsToConsoleAndWait("RuntimeInitializeOnLoadMethods Static Constructor");
	}
    
	[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
	private static void SubSystemRegistration()
	{
		UtilsScript.PrintFormattedMsgsToConsoleAndWait("SubsystemRegistration");
	}
    
	[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterAssembliesLoaded)]
	private static void AfterAssembliesLoaded()
	{
		UtilsScript.PrintFormattedMsgsToConsoleAndWait("AfterAssembliesLoaded");
	}
    
	[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSplashScreen)]
	private static void BeforeSplashScreen()
	{
		UtilsScript.PrintFormattedMsgsToConsoleAndWait("BeforeSplashScreen");
	}
    
	[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
	private static void BeforeSceneLoad()
	{
		UtilsScript.PrintFormattedMsgsToConsoleAndWait("BeforeSceneLoad");
	}
    
	[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterSceneLoad)]
	private static void AfterSceneLoad()
	{
		UtilsScript.PrintFormattedMsgsToConsoleAndWait("AfterSceneLoad");
	}
    
	[RuntimeInitializeOnLoadMethod]
	private static void RuntimeInitializeOnLoadMethodDefault()
	{
		UtilsScript.PrintFormattedMsgsToConsoleAndWait("RuntimeInitializeOnLoadMethodDefault");
	}
}

public class UtilsScript : MonoBehaviour
{
    private static readonly Stopwatch Stopwatch = Stopwatch.StartNew();

    public static void PrintFormattedMsgsToConsoleAndWait(string methodIdentifier)
    {
        Thread thisThread = Thread.CurrentThread;
        Debug.LogWarning($"<TEST_WARN>: {methodIdentifier} just started running: {Stopwatch.ElapsedMilliseconds.ToString()}ms , " +
                         $"Thread info: Name: {thisThread.Name}, ID: {thisThread.ManagedThreadId.ToString()}, Priority: {thisThread.Priority}, " +
                         $"IsBackground: {thisThread.IsBackground.ToString()}");
        Thread.Sleep(1500);
        Debug.LogWarning($"<TEST_WARN>: {methodIdentifier} just finished running: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
}
```

## Test 3 scripts
```c#
public class MainGoScript : MonoBehaviour
{
    private bool _updateRun;
    private bool _fixedUpdateRun;
    private bool _lateUpdateRun;

    public MainGoScript()
    {
        UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("MainGoScript Constructor");
    }
    
    static MainGoScript()
    {
        UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("MainGoScript Static Constructor");
    }
    
    private void Awake()
    {
        UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("Awake");
    }

    private void Start()
    {
        UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("Start");
    }

    private void OnEnable()
    {
        UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("OnEnable");
    }

    private void Update()
    {
        if (!_updateRun)
        {
            UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("Update");
            _updateRun = true;
        }
    }

    private void FixedUpdate()
    {
        if (!_fixedUpdateRun)
        {
            UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("FixedUpdate");
            _fixedUpdateRun = true;
        }
    }

    private void LateUpdate()
    {
        if (!_lateUpdateRun)
        {
            UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("LateUpdate");
            _lateUpdateRun = true;
        }
    }
}

//[UpdateInGroup(typeof(SimulationSystemGroup))]    // Systems run in the SimulationSystemGroup by default, from what I've read.
public partial class NoDecorationSystem : SystemBase
{
    private bool _updateRun;
    
    public NoDecorationSystem()
    {
        UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("NoDecorationSystem Constructor");
    }
    
    static NoDecorationSystem()
    {
        UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("NoDecorationSystem Static Constructor");
    }
    
    protected override void OnCreate()
    {
        UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("NoDecorationSystem OnCreate");
    }
    
    protected override void OnUpdate()
    {
        if (_updateRun)
            return;
        
        UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("NoDecorationSystem OnUpdate");
        _updateRun = true;
    }
}

[UpdateInGroup(typeof(FixedStepSimulationSystemGroup))]
public partial class FixedStepSimulationSystemGroupSystem : SystemBase
{
    private bool _updateRun;

    public FixedStepSimulationSystemGroupSystem()
    {
        UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("FixedStepSimulationSystemGroup Constructor");
    }
    
    static FixedStepSimulationSystemGroupSystem()
    {
        UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("FixedStepSimulationSystemGroup Static Constructor");
    }
    
    protected override void OnCreate()
    {
        UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("FixedStepSimulationSystemGroup OnCreate");
    }
    
    protected override void OnUpdate()
    {
        if (_updateRun)
            return;
        
        UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("FixedStepSimulationSystemGroup OnUpdate");
        _updateRun = true;
    }
}

[UpdateInGroup(typeof(LateSimulationSystemGroup))]
public partial class LateSimulationSystemGroupSystem : SystemBase
{
    private bool _updateRun;

    public LateSimulationSystemGroupSystem()
    {
        UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("LateSimulationSystemGroup Constructor");
    }
    
    static LateSimulationSystemGroupSystem()
    {
        UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("LateSimulationSystemGroup Static Constructor");
    }
    
    protected override void OnCreate()
    {
        UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("LateSimulationSystemGroup OnCreate");
    }
    
    protected override void OnUpdate()
    {
        if (_updateRun)
            return;
        
        UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("LateSimulationSystemGroup OnUpdate");
        _updateRun = true;
    }
}

public static class RuntimeInitializeOnLoadMethods
{
	static RuntimeInitializeOnLoadMethods()
	{
		UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("RuntimeInitializeOnLoadMethods Static Constructor");
	}
    
	[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
	private static void SubSystemRegistration()
	{
		UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("SubsystemRegistration");
	}
    
	[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterAssembliesLoaded)]
	private static void AfterAssembliesLoaded()
	{
		UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("AfterAssembliesLoaded");
	}
    
	[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSplashScreen)]
	private static void BeforeSplashScreen()
	{
		UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("BeforeSplashScreen");
	}
    
	[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
	private static void BeforeSceneLoad()
	{
		UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("BeforeSceneLoad");
	}
    
	[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterSceneLoad)]
	private static void AfterSceneLoad()
	{
		UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("AfterSceneLoad");
	}
    
	[RuntimeInitializeOnLoadMethod]
	private static void RuntimeInitializeOnLoadMethodDefault()
	{
		UtilsScript.PrintFormattedMsgToConsoleAndDoBackgroundThread("RuntimeInitializeOnLoadMethodDefault");
	}
}

public class UtilsScript : MonoBehaviour
{
	private static readonly Stopwatch Stopwatch = Stopwatch.StartNew();

    public static void PrintFormattedMsgToConsoleAndDoBackgroundThread(string methodIdentifier)
    {
        Debug.LogWarning($"<TEST_WARN>: {methodIdentifier} just ran: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
        ThreadPool.QueueUserWorkItem(PrintFormattedMsgsToConsole, methodIdentifier);
    }

    private static void PrintFormattedMsgsToConsole(object methodIdentifierInObject)
    {
	    string methodIdentifier = (string)methodIdentifierInObject;
	    Thread thisThread = Thread.CurrentThread;
	    Debug.LogWarning($"<TEST_WARN>: {methodIdentifier} just started running in background: {Stopwatch.ElapsedMilliseconds.ToString()}ms , " +
	                     $"Thread info: Name: {thisThread.Name}, ID: {thisThread.ManagedThreadId.ToString()}, Priority: {thisThread.Priority}, " +
	                     $"IsBackground: {thisThread.IsBackground.ToString()}");
	    Thread.Sleep(1500);
	    Debug.LogWarning($"<TEST_WARN>: {methodIdentifier} just finished running in background: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
}
```