# The problem
The usual way of running code in a Unity project depends on whether you are running your code in GameObjects or Systems:
* For GameObjects, you attach your scripts to a GameObject, then place your code inside either a Start() or Update() method, depending on if you want the code to run once in it's lifetime, or once every frame. If you have any GameObjects defined in the scene that Unity loads at startup, any scripts attached to those GameObjects will run from the moment you start the game.
* For Systems, you derive your classes from SystemBase. At this point, you then have to add an OnUpdate method which will run at intervals defined by the UpdateGroup your system is part of. By default, systems are in the SimulationSystemGroup, which means OpUpdate will run once per frame (unless [measures are taken that prevent this](https://docs.unity3d.com/Packages/com.unity.entities@1.0/api/Unity.Entities.SystemBase.OnUpdate.html)). 

When you start your game, free versions of Unity show a splash screen before showing the game's content. The main problem I've observed is that this splash screen also blocks all MonoBehaviour and System methods from running until finished.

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
* The second test also measured the impact of adding a 1 second Sleep call to each method to measure the impacts of some simulated long running pieces of code on the engine, and if they had an effect on when the other methods executed.
* The final test involved each of the above methods creating a separate thread that runs a 1 second Sleep call, to test the impact on startup performance that this had versus Test 2.

Each of the above tests were run in both the Player and Editor. The Player version was built using the default Windows x64 settings. The Editor version was run in the Windows Editor with Domain Reloading disabled and enabled. All of these tests were done using Unity 2022.3.9


# Results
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

Additionally, these two messages were printed in the Editor's console while building the player:
* <TEST_WARN>: MainGoScript Constructor just ran: 427135ms
* <TEST_WARN>: MainGoScript Constructor just ran: 433050ms


### Editor results with Domain Reloading enabled:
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
* <TEST_WARN>: MainGoScript Constructor just ran: 8949ms

All of these log messages except the last were printed after entering Play Mode. The last MainGoScript Constructor message was printed after exiting Play Mode.


### Editor results with Domain Reloading disabled:
With Domain Reloading disabled, things changed somewhat.

These two messages were printed in the console after starting the Editor:
* <TEST_WARN>: MainGoScript Static Constructor just ran: 0ms
* <TEST_WARN>: MainGoScript Constructor just ran: 1ms

These are the results for the first time entering Play Mode after launching the Editor or disabling Domain Reloading:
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
* <TEST_WARN>: MainGoScript Constructor just ran: 120311ms

All of these log messages except the last were printed after entering Play Mode. The last MainGoScript Constructor message was printed after exiting Play Mode.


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
* <TEST_WARN>: MainGoScript Constructor just ran: 258847ms

Keep in mind that these results are normal for these scripts with Domain Reloading disabled. The Editor is not taking half-a-dozen or hundreds of seconds to enter Play Mode. It happens pretty much instantly on my PC (and definitely faster than with Domain Reloading enabled).

These large times are because the StopWatch instance is being stored in a Static field, which [is not reset when Play Mode is entered](https://docs.unity3d.com/Manual/DomainReloading.html). ---- MOVE THIS TO CONCLUSIONS SECTION ----


### Test 2
These are the results of running the second script noted in the "**Testing code**" section.

These are the results from running it in the Editor:
* <TEST_WARN>: EngineManager Static Constructor just started running: 0ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: EngineManager Static Constructor just finished running: 3005ms
* <TEST_WARN>: EngineManager Constructor just started running: 3006ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: EngineManager Constructor just finished running: 6007ms
* <TEST_WARN>: EngineManager Constructor just started running: 7908ms , Thread info: Name: , ID: 55, Priority: Normal, IsBackground: False
* <TEST_WARN>: EngineManager Constructor just finished running: 10911ms
* <TEST_WARN>: SubsystemRegistration just started running: 10918ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: SubsystemRegistration just finished running: 13918ms
* <TEST_WARN>: AfterAssembliesLoaded just started running: 13921ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: AfterAssembliesLoaded just finished running: 16922ms
* <TEST_WARN>: BeforeSplashScreen just started running: 16923ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: BeforeSplashScreen just finished running: 19925ms
* <TEST_WARN>: BeforeSceneLoad just started running: 19943ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: BeforeSceneLoad just finished running: 22943ms
* <TEST_WARN>: Awake just started running: 22945ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: Awake just finished running: 25945ms
* <TEST_WARN>: OnEnable just started running: 25946ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: OnEnable just finished running: 28947ms
* <TEST_WARN>: AfterSceneLoad just started running: 29013ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: AfterSceneLoad just finished running: 32013ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethod just started running: 32014ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: RuntimeInitializeOnLoadMethod just finished running: 35015ms
* <TEST_WARN>: Start just started running: 35027ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: Start just finished running: 38027ms
* <TEST_WARN>: FixedUpdate just started running: 38029ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: FixedUpdate just finished running: 41029ms
* <TEST_WARN>: Update just started running: 41036ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: Update just finished running: 44037ms
* <TEST_WARN>: LateUpdate just started running: 44039ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: LateUpdate just finished running: 47040ms


These are the results of the built version:
* <TEST_WARN>: EngineManager Static Constructor just started running: 0ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: EngineManager Static Constructor just finished running: 3021ms
* <TEST_WARN>: SubsystemRegistration just started running: 3021ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: SubsystemRegistration just finished running: 6021ms
* <TEST_WARN>: AfterAssembliesLoaded just started running: 6024ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: AfterAssembliesLoaded just finished running: 9027ms
* <TEST_WARN>: BeforeSplashScreen just started running: 9132ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: BeforeSplashScreen just finished running: 12137ms
* <TEST_WARN>: EngineManager Constructor just started running: 12143ms , Thread info: Name: , ID: 3, Priority: Normal, IsBackground: False
* <TEST_WARN>: EngineManager Constructor just finished running: 15143ms
* <TEST_WARN>: BeforeSceneLoad just started running: 15210ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: BeforeSceneLoad just finished running: 18209ms
* <TEST_WARN>: Awake just started running: 18210ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: Awake just finished running: 21210ms
* <TEST_WARN>: OnEnable just started running: 21211ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: OnEnable just finished running: 24211ms
* <TEST_WARN>: AfterSceneLoad just started running: 24218ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: AfterSceneLoad just finished running: 27219ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethod just started running: 27219ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: RuntimeInitializeOnLoadMethod just finished running: 30220ms
* <TEST_WARN>: Start just started running: 30749ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: Start just finished running: 33749ms
* <TEST_WARN>: FixedUpdate just started running: 33750ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: FixedUpdate just finished running: 36750ms
* <TEST_WARN>: Update just started running: 36759ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: Update just finished running: 39759ms
* <TEST_WARN>: LateUpdate just started running: 39761ms , Thread info: Name: , ID: 1, Priority: Normal, IsBackground: False
* <TEST_WARN>: LateUpdate just finished running: 42762ms


In the editor run, there was a 35-40 second delay before the Editor managed to enter Play Mode. This appear to be because Unity finishes running the static Constructor, the two non-static Constructor runs, and all of the RuntimeInitializeOnLoadMethod methods before Play Mode is entered. 

Running the built version was also noticeably delayed compared to the first test. There was a delay in a window appearing after the program's icon appeared on the taskbar, as well as a delay before the splash screen ended. The splash screen also never drew the "Powered by Unity" animation; It just went straight from what appears to be the first frame of the animation to the game camera's view.

Unity also runs most of the code in Thread 1 (presumably the Main thread), with a Public Constructor run being the only exception. It doesn't give either of the observed threads a name. They are also not background threads, and have a Normal priority. 


### Test 3
These are the results of running the second script with the test 3 modification noted in the "**Testing code**" section.

These are the results from running it in the Editor:
* <TEST_WARN>: EngineManager Static Constructor just ran: 0ms
* <TEST_WARN>: EngineManager Constructor just ran in main thread: 4ms
* <TEST_WARN>: EngineManager Constructor just started running in a separate thread: 1858ms , Thread info: ID: 127
* <TEST_WARN>: EngineManager Constructor just finished running in a separate thread: 4860ms
* <TEST_WARN>: SubsystemRegistration just ran: 4865ms
* <TEST_WARN>: AfterAssembliesLoaded just ran: 4867ms
* <TEST_WARN>: BeforeSplashScreen just ran: 4867ms
* <TEST_WARN>: BeforeSceneLoad just ran: 4883ms
* <TEST_WARN>: Awake just ran: 4884ms
* <TEST_WARN>: OnEnable just ran: 4884ms
* <TEST_WARN>: AfterSceneLoad just ran: 4966ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just ran: 4967ms
* <TEST_WARN>: Start just ran: 5010ms
* <TEST_WARN>: FixedUpdate just ran for the first time: 5011ms
* <TEST_WARN>: Update just ran for the first time: 5016ms
* <TEST_WARN>: LateUpdate just ran for the first time: 5017ms


These are the results of the built version:
* <TEST_WARN>: EngineManager Static Constructor just ran: 0ms
* <TEST_WARN>: SubsystemRegistration just ran: 3ms
* <TEST_WARN>: AfterAssembliesLoaded just ran: 4ms
* <TEST_WARN>: BeforeSplashScreen just ran: 41ms
* <TEST_WARN>: EngineManager Constructor just started running in a separate thread: 48ms , Thread info: ID: 3
* <TEST_WARN>: EngineManager Constructor just finished running in a separate thread: 3050ms
* <TEST_WARN>: BeforeSceneLoad just ran: 3126ms
* <TEST_WARN>: Awake just ran: 3126ms
* <TEST_WARN>: OnEnable just ran: 3127ms
* <TEST_WARN>: AfterSceneLoad just ran: 3132ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just ran: 3132ms
* <TEST_WARN>: Start just ran: 3645ms
* <TEST_WARN>: FixedUpdate just ran for the first time: 3646ms
* <TEST_WARN>: Update just ran for the first time: 3651ms
* <TEST_WARN>: LateUpdate just ran for the first time: 3652ms


As was the case in Test 2, the Unity Editor was delayed in entering Play Mode. Specifically, there was a message box which reported that the Editor was waiting for some code to finish running. For the built version, the same delay in a window appearing after the program's icon appeared on the taskbar that was observed in Test 2 was present in this build. On the other hand, the delay before the splash screen ended was not present. That said, the splash screen also never drew the "Powered by Unity" animation. Instead, as soon as the game's window appeared, it just went straight from what appears to be the first frame of the animation to the game camera's view.


### Test 4
These are the results of running the third script noted in the "**Testing code**" section.

These are the results from running it in the Editor:
* <TEST_WARN>: EngineManager Static Constructor just ran: 2ms
* <TEST_WARN>: EngineManager Constructor just ran: 5ms
* <TEST_WARN>: EngineManager Static Constructor just started running in a separate thread: 4ms , Thread info: ID: 205
* <TEST_WARN>: EngineManager Constructor just started running in a separate thread: 5ms , Thread info: ID: 206
* <TEST_WARN>: EngineManager Constructor just ran: 1948ms
* <TEST_WARN>: EngineManager Constructor just started running in a separate thread: 1948ms , Thread info: ID: 212
* <TEST_WARN>: SubsystemRegistration just ran: 1957ms
* <TEST_WARN>: SubsystemRegistration just started running in a separate thread: 1957ms , Thread info: ID: 213
* <TEST_WARN>: AfterAssembliesLoaded just ran: 1959ms
* <TEST_WARN>: AfterAssembliesLoaded just started running in a separate thread: 1960ms , Thread info: ID: 214
* <TEST_WARN>: BeforeSplashScreen just ran: 1960ms
* <TEST_WARN>: BeforeSplashScreen just started running in a separate thread: 1960ms , Thread info: ID: 215
* <TEST_WARN>: BeforeSceneLoad just ran: 1980ms
* <TEST_WARN>: BeforeSceneLoad just started running in a separate thread: 1980ms , Thread info: ID: 216
* <TEST_WARN>: Awake just ran: 1981ms
* <TEST_WARN>: Awake just started running in a separate thread: 1981ms , Thread info: ID: 217
* <TEST_WARN>: OnEnable just ran: 1982ms
* <TEST_WARN>: OnEnable just started running in a separate thread: 1982ms , Thread info: ID: 218
* <TEST_WARN>: AfterSceneLoad just ran: 2074ms
* <TEST_WARN>: AfterSceneLoad just started running in a separate thread: 2074ms , Thread info: ID: 219
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just ran: 2075ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just started running in a separate thread: 2075ms , Thread info: ID: 220
* <TEST_WARN>: Start just ran: 2086ms
* <TEST_WARN>: Start just started running in a separate thread: 2086ms , Thread info: ID: 221
* <TEST_WARN>: FixedUpdate just ran for the first time: 2088ms
* <TEST_WARN>: FixedUpdate just started running in a separate thread: 2088ms , Thread info: ID: 222
* <TEST_WARN>: Update just ran for the first time: 2093ms
* <TEST_WARN>: Update just started running in a separate thread: 2093ms , Thread info: ID: 223
* <TEST_WARN>: LateUpdate just ran for the first time: 2095ms
* <TEST_WARN>: LateUpdate just started running in a separate thread: 2095ms , Thread info: ID: 224
* <TEST_WARN>: EngineManager Constructor just finished running in a separate thread: 3006ms
* <TEST_WARN>: EngineManager Static Constructor just finished running in a separate thread: 3006ms
* <TEST_WARN>: EngineManager Constructor just finished running in a separate thread: 4950ms
* <TEST_WARN>: SubsystemRegistration just finished running in a separate thread: 4958ms
* <TEST_WARN>: AfterAssembliesLoaded just finished running in a separate thread: 4960ms
* <TEST_WARN>: BeforeSplashScreen just finished running in a separate thread: 4961ms
* <TEST_WARN>: BeforeSceneLoad just finished running in a separate thread: 4981ms
* <TEST_WARN>: Awake just finished running in a separate thread: 4982ms
* <TEST_WARN>: OnEnable just finished running in a separate thread: 4983ms
* <TEST_WARN>: AfterSceneLoad just finished running in a separate thread: 5074ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just finished running in a separate thread: 5075ms
* <TEST_WARN>: Start just finished running in a separate thread: 5086ms
* <TEST_WARN>: FixedUpdate just finished running in a separate thread: 5088ms
* <TEST_WARN>: Update just finished running in a separate thread: 5094ms
* <TEST_WARN>: LateUpdate just finished running in a separate thread: 5096ms


These are the results of the built version:
* <TEST_WARN>: EngineManager Static Constructor just ran: 2ms
* <TEST_WARN>: SubsystemRegistration just ran: 5ms
* <TEST_WARN>: SubsystemRegistration just started running in a separate thread: 5ms , Thread info: ID: 4
* <TEST_WARN>: EngineManager Static Constructor just started running in a separate thread: 5ms , Thread info: ID: 3
* <TEST_WARN>: AfterAssembliesLoaded just ran: 9ms
* <TEST_WARN>: AfterAssembliesLoaded just started running in a separate thread: 9ms , Thread info: ID: 5
* <TEST_WARN>: BeforeSplashScreen just ran: 48ms
* <TEST_WARN>: BeforeSplashScreen just started running in a separate thread: 48ms , Thread info: ID: 6
* <TEST_WARN>: EngineManager Constructor just started running in a separate thread: 61ms , Thread info: ID: 8
* <TEST_WARN>: EngineManager Constructor just ran: 61ms
* <TEST_WARN>: BeforeSceneLoad just ran: 2078ms
* <TEST_WARN>: BeforeSceneLoad just started running in a separate thread: 2078ms , Thread info: ID: 9
* <TEST_WARN>: Awake just ran: 2078ms
* <TEST_WARN>: Awake just started running in a separate thread: 2078ms , Thread info: ID: 10
* <TEST_WARN>: OnEnable just started running in a separate thread: 2078ms , Thread info: ID: 11
* <TEST_WARN>: OnEnable just ran: 2078ms
* <TEST_WARN>: AfterSceneLoad just started running in a separate thread: 2089ms , Thread info: ID: 12
* <TEST_WARN>: AfterSceneLoad just ran: 2089ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just ran: 2089ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just started running in a separate thread: 2089ms , Thread info: ID: 13
* <TEST_WARN>: Start just started running in a separate thread: 2603ms , Thread info: ID: 14
* <TEST_WARN>: Start just ran: 2603ms
* <TEST_WARN>: FixedUpdate just ran for the first time: 2604ms
* <TEST_WARN>: FixedUpdate just started running in a separate thread: 2604ms , Thread info: ID: 15
* <TEST_WARN>: Update just ran for the first time: 2611ms
* <TEST_WARN>: Update just started running in a separate thread: 2611ms , Thread info: ID: 16
* <TEST_WARN>: LateUpdate just started running in a separate thread: 2612ms , Thread info: ID: 17
* <TEST_WARN>: LateUpdate just ran for the first time: 2612ms
* <TEST_WARN>: AfterAssembliesLoaded just finished running in a separate thread: 3009ms
* <TEST_WARN>: EngineManager Static Constructor just finished running in a separate thread: 3009ms
* <TEST_WARN>: SubsystemRegistration just finished running in a separate thread: 3009ms
* <TEST_WARN>: BeforeSplashScreen just finished running in a separate thread: 3048ms
* <TEST_WARN>: EngineManager Constructor just finished running in a separate thread: 3061ms
* <TEST_WARN>: Awake just finished running in a separate thread: 5079ms
* <TEST_WARN>: BeforeSceneLoad just finished running in a separate thread: 5079ms
* <TEST_WARN>: OnEnable just finished running in a separate thread: 5080ms
* <TEST_WARN>: AfterSceneLoad just finished running in a separate thread: 5090ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just finished running in a separate thread: 5090ms
* <TEST_WARN>: Start just finished running in a separate thread: 5603ms
* <TEST_WARN>: FixedUpdate just finished running in a separate thread: 5605ms
* <TEST_WARN>: Update just finished running in a separate thread: 5611ms
* <TEST_WARN>: LateUpdate just finished running in a separate thread: 5612ms

With this test, performance of the Editor and built versions returned to normal. The delays that previously prevented the Editor from entering Play Mode were no longer present. The built version also now performed as it should. The game's window appeared as soon as it's taskbar icon appeared, and the splash screen appeared and ran as normal.


## Interpretation of results
### Test 1
The Unity engine runs the startup methods in the following order for built versions:
* Class' Static Constructor
* RuntimeInitializeOnLoadMethod with SubsystemRegistration argument
* RuntimeInitializeOnLoadMethod with AfterAssembliesLoaded argument
* RuntimeInitializeOnLoadMethod with BeforeSplashScreen argument
* Class' Public Constructor
* RuntimeInitializeOnLoadMethod with BeforeSceneLoad argument
* MonoBehavior's Awake method
* MonoBehavior's OnEnable method
* RuntimeInitializeOnLoadMethod with AfterSceneLoad argument
* RuntimeInitializeOnLoadMethod with no/default argument
* MonoBehavior's Start method
* MonoBehavior's FixedUpdate method
* MonoBehavior's Update method
* MonoBehavior's LateUpdate method

The Editor version runs these methods in almost the same order. The only difference is that the two Public Constructor runs happens between the Static Constructor and RuntimeInitializeOnLoadMethod with SubsystemRegistration, instead of between BeforeSplashScreen and BeforeSceneLoad.

The timing of the built version's method calls also indicates that the Constructors, as well as RuntimeInitializeOnLoadMethod with the SubsystemRegistration, AfterAssembliesLoaded, or BeforeSplashScreen argument runs before the splash screen starts. The splash screen then blocks the rest of the methods from executing until it is finished.

The Editor version's timings indicate that every method is executed sequentially with no significant delay between them. The Static and first Public Constructor runs probably happen while the Editor is still setting up some things in the game instance, with the rest happening after this is finished.


### Test 2
The results indicate that the observed delays and oddities happened because each method ran at it's specific time, in the same order as in Test 1, and the next method ran only after the previous one finished. Additionally, Unity appears to run almost every single method in the main thread, or at least the Editor runs them in the game's environment main thread (not necessarily the Editor's main thread). The only exception to this rule is the non-static Constructor. The built version runs it once in a separate thread. The Editor runs this non-static Constructor twice. The first happens in the main thread, but the next runs in a separate thread. That said, it appears that even though the Constructor was running in a separate thread from the other methods, the engine still blocked the main thread from proceeding while it waited for the Constructor to finish before executing the next method in the queue (SubsystemRegistration or BeforeSceneLoad).


### Test 3
As was observed in Test 2, the background thread Unity uses to run the non-Static Constructor blocks the main thread from running until it is finished.


### Test 4
To likely no surprise of anyone reading this, pushing the long running code into separate threads independent of Unity's control for each startup method means that Unity's performance is back to Test 1 levels. 


## Conclusions and Recommendations
My recommendation, from the data gathered for this report, is to use a static method with the RuntimeInitializeOnLoadMethod attribute attached to it. This attribute should also be declared with the BeforeSceneLoad argument, as can be seen in the code block below. This, in my opinion, gives the best balance between running your code before the splash screen's delays, and giving Unity enough time to get itself setup for your game to run.
```c#
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
    private static void Init()
    {
        // Your code goes here.
    }
```

Alternatively, if you have to have your code run as soon as possible after your game starts running, I would normally recommend putting it in a Static Constructor. However, in the editor, the Constructors were called any time the script was compiled, including after making changes to it and while building the Windows version. For this reason, my recommendation here is a static method with the RuntimeInitializeOnLoadMethod attribute attached and SubsystemRegistration argument declared. Alternatively, you can still use the Static Constructor without the problems it causes in the Editor with the following:
```c#
#if UNITY_EDITOR
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
    private static void Init()
    {
        // Your code goes here.
    }
#else
    static ClassName()
    {
        // Your code goes here.
    }
#endif
```

or this:
```c#
#if !UNITY_EDITOR
    static ClassName()
    {
        Init();
    }
#else
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
#endif
    private static void Init()
    {
        // Your code goes here.
    }
```


Keep in mind that all of these methods will block the main thread until they finish. Because of this, if your code takes more around 200 milliseconds to run, it is best to have your chosen method create a thread that will be used to execute your early running code. This will prevent the main thread from being blocked, but will also mean that you won't have access to much of Unity's API.


## Testing code
I am licensing all code on this wiki page under the [CC0](https://creativecommons.org/share-your-work/public-domain/cc0/), which effectively means that you can do whatever you want with it. 

This test script was used to gather the first set of results for Test 1, to check when each method runs in relation to each other:
```c#
public class MainGoScript : MonoBehaviour
{
    private bool _updateRun;
    private bool _fixedUpdateRun;
    private bool _lateUpdateRun;

    public MainGoScript()
    {
        Debug.LogWarning($"<TEST_WARN>: MainGoScript Constructor just started running: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    static MainGoScript()
    {
        Debug.LogWarning($"<TEST_WARN>: MainGoScript Static Constructor just ran: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    private void Awake()
    {
        Debug.LogWarning($"<TEST_WARN>: Awake just ran: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }

    private void Start()
    {
        Debug.LogWarning($"<TEST_WARN>: Start just ran: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }

    private void OnEnable()
    {
        Debug.LogWarning($"<TEST_WARN>: OnEnable just ran: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }

    private void Update()
    {
        if (!_updateRun)
        {
            Debug.LogWarning($"<TEST_WARN>: Update just ran for the first time: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
            _updateRun = true;
        }
    }

    private void FixedUpdate()
    {
        if (!_fixedUpdateRun)
        {
            Debug.LogWarning($"<TEST_WARN>: FixedUpdate just ran for the first time: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
            _fixedUpdateRun = true;
        }
    }

    private void LateUpdate()
    {
        if (!_lateUpdateRun)
        {
            Debug.LogWarning($"<TEST_WARN>: LateUpdate just ran for the first time: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
            _lateUpdateRun = true;
        }
    }
}

public partial class NoDecorationSystem : SystemBase
{
    private bool _updateRun;
    
    public NoDecorationSystem()
    {
        Debug.LogWarning($"<TEST_WARN>: NoDecorationSystem Constructor just started running: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    static NoDecorationSystem()
    {
        Debug.LogWarning($"<TEST_WARN>: NoDecorationSystem Static Constructor just ran: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    protected override void OnCreate()
    {
        Debug.LogWarning($"<TEST_WARN>: NoDecorationSystem OnCreate just ran: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    protected override void OnUpdate()
    {
        if (!_updateRun)
            return;
        
        Debug.LogWarning($"<TEST_WARN>: NoDecorationSystem OnUpdate just ran: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
}

[UpdateInGroup(typeof(FixedStepSimulationSystemGroup))]
public partial class FixedStepSimulationSystemGroupSystem : SystemBase
{
    private bool _updateRun;

    public FixedStepSimulationSystemGroupSystem()
    {
        Debug.LogWarning($"<TEST_WARN>: FixedStepSimulationSystemGroup Constructor just started running: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    static FixedStepSimulationSystemGroupSystem()
    {
        Debug.LogWarning($"<TEST_WARN>: FixedStepSimulationSystemGroup Static Constructor just ran: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    protected override void OnCreate()
    {
        Debug.LogWarning($"<TEST_WARN>: FixedStepSimulationSystemGroup OnCreate just ran: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    protected override void OnUpdate()
    {
        if (!_updateRun)
            return;
        
        Debug.LogWarning($"<TEST_WARN>: FixedStepSimulationSystemGroup OnUpdate just ran: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
}

[UpdateInGroup(typeof(LateSimulationSystemGroup))]
public partial class LateSimulationSystemGroupSystem : SystemBase
{
    private bool _updateRun;

    public LateSimulationSystemGroupSystem()
    {
        Debug.LogWarning($"<TEST_WARN>: LateSimulationSystemGroup Constructor just started running: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    static LateSimulationSystemGroupSystem()
    {
        Debug.LogWarning($"<TEST_WARN>: LateSimulationSystemGroup Static Constructor just ran: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    protected override void OnCreate()
    {
        Debug.LogWarning($"<TEST_WARN>: LateSimulationSystemGroup OnCreate just ran: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    protected override void OnUpdate()
    {
        if (!_updateRun)
            return;
        
        Debug.LogWarning($"<TEST_WARN>: LateSimulationSystemGroup OnUpdate just ran: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
}

public static class RuntimeInitializeOnLoadMethods
{
	static RuntimeInitializeOnLoadMethods()
	{
		Debug.LogWarning($"<TEST_WARN>: RuntimeInitializeOnLoadMethods Static Constructor just ran: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
	}
    
	[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
	private static void SubSystemRegistration()
	{
		Debug.LogWarning($"<TEST_WARN>: SubsystemRegistration just ran: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
	}
    
	[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterAssembliesLoaded)]
	private static void AfterAssembliesLoaded()
	{
		Debug.LogWarning($"<TEST_WARN>: AfterAssembliesLoaded just ran: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
	}
    
	[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSplashScreen)]
	private static void BeforeSplashScreen()
	{
		Debug.LogWarning($"<TEST_WARN>: BeforeSplashScreen just ran: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
	}
    
	[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
	private static void BeforeSceneLoad()
	{
		Debug.LogWarning($"<TEST_WARN>: BeforeSceneLoad just ran: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
	}
    
	[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterSceneLoad)]
	private static void AfterSceneLoad()
	{
		Debug.LogWarning($"<TEST_WARN>: AfterSceneLoad just ran: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
	}
    
	[RuntimeInitializeOnLoadMethod]
	private static void RuntimeInitializeOnLoadMethodDefault()
	{
		Debug.LogWarning($"<TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just ran: {StopwatchContainerScript.Stopwatch.ElapsedMilliseconds.ToString()}ms");
	}
}

public class StopwatchContainerScript : MonoBehaviour
{
    public static readonly Stopwatch Stopwatch = Stopwatch.StartNew();
}
```

This test script was used to gather the second set of results for Test 2, to check whether a startup method that takes a long time to run blocks other methods from running, as well as identify which threads are being used to run them:
```c#
public class EngineManager : MonoBehaviour
{
    private bool _updateRun;
    private bool _fixedUpdateRun;
    private bool _lateUpdateRun;
    private static readonly Stopwatch Stopwatch = Stopwatch.StartNew();

    public EngineManager()
    {
        Thread thisThread = Thread.CurrentThread;
        Debug.LogWarning($"<TEST_WARN>: EngineManager Constructor just started running: {Stopwatch.ElapsedMilliseconds.ToString()}ms , " +
                         $"Thread info: Name: {thisThread.Name}, ID: {thisThread.ManagedThreadId.ToString()}, Priority: {thisThread.Priority}, " +
                         $"IsBackground: {thisThread.IsBackground.ToString()}");
        Thread.Sleep(3000);
        Debug.LogWarning($"<TEST_WARN>: EngineManager Constructor just finished running: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    static EngineManager()
    {
        Thread thisThread = Thread.CurrentThread;
        Debug.LogWarning($"<TEST_WARN>: EngineManager Static Constructor just started running: {Stopwatch.ElapsedMilliseconds.ToString()}ms , " +
                         $"Thread info: Name: {thisThread.Name}, ID: {thisThread.ManagedThreadId.ToString()}, Priority: {thisThread.Priority}, " +
                         $"IsBackground: {thisThread.IsBackground.ToString()}");
        Thread.Sleep(3000);
        Debug.LogWarning($"<TEST_WARN>: EngineManager Static Constructor just finished running: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
    private static void SubSystemRegistration()
    {
        Thread thisThread = Thread.CurrentThread;
        Debug.LogWarning($"<TEST_WARN>: SubsystemRegistration just started running: {Stopwatch.ElapsedMilliseconds.ToString()}ms , " +
                         $"Thread info: Name: {thisThread.Name}, ID: {thisThread.ManagedThreadId.ToString()}, Priority: {thisThread.Priority}, " +
                         $"IsBackground: {thisThread.IsBackground.ToString()}");
        Thread.Sleep(3000);
        Debug.LogWarning($"<TEST_WARN>: SubsystemRegistration just finished running: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterAssembliesLoaded)]
    private static void AfterAssembliesLoaded()
    {
        Thread thisThread = Thread.CurrentThread;
        Debug.LogWarning($"<TEST_WARN>: AfterAssembliesLoaded just started running: {Stopwatch.ElapsedMilliseconds.ToString()}ms , " +
                         $"Thread info: Name: {thisThread.Name}, ID: {thisThread.ManagedThreadId.ToString()}, Priority: {thisThread.Priority}, " +
                         $"IsBackground: {thisThread.IsBackground.ToString()}");
        Thread.Sleep(3000);
        Debug.LogWarning($"<TEST_WARN>: AfterAssembliesLoaded just finished running: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSplashScreen)]
    private static void BeforeSplashScreen()
    {
        Thread thisThread = Thread.CurrentThread;
        Debug.LogWarning($"<TEST_WARN>: BeforeSplashScreen just started running: {Stopwatch.ElapsedMilliseconds.ToString()}ms , " +
                         $"Thread info: Name: {thisThread.Name}, ID: {thisThread.ManagedThreadId.ToString()}, Priority: {thisThread.Priority}, " +
                         $"IsBackground: {thisThread.IsBackground.ToString()}");
        Thread.Sleep(3000);
        Debug.LogWarning($"<TEST_WARN>: BeforeSplashScreen just finished running: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
    private static void BeforeSceneLoad()
    {
        Thread thisThread = Thread.CurrentThread;
        Debug.LogWarning($"<TEST_WARN>: BeforeSceneLoad just started running: {Stopwatch.ElapsedMilliseconds.ToString()}ms , " +
                         $"Thread info: Name: {thisThread.Name}, ID: {thisThread.ManagedThreadId.ToString()}, Priority: {thisThread.Priority}, " +
                         $"IsBackground: {thisThread.IsBackground.ToString()}");
        Thread.Sleep(3000);
        Debug.LogWarning($"<TEST_WARN>: BeforeSceneLoad just finished running: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterSceneLoad)]
    private static void AfterSceneLoad()
    {
        Thread thisThread = Thread.CurrentThread;
        Debug.LogWarning($"<TEST_WARN>: AfterSceneLoad just started running: {Stopwatch.ElapsedMilliseconds.ToString()}ms , " +
                         $"Thread info: Name: {thisThread.Name}, ID: {thisThread.ManagedThreadId.ToString()}, Priority: {thisThread.Priority}, " +
                         $"IsBackground: {thisThread.IsBackground.ToString()}");
        Thread.Sleep(3000);
        Debug.LogWarning($"<TEST_WARN>: AfterSceneLoad just finished running: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    [RuntimeInitializeOnLoadMethod]
    private static void RuntimeInitializeOnLoadMethodDefault()
    {
        Thread thisThread = Thread.CurrentThread;
        Debug.LogWarning($"<TEST_WARN>: RuntimeInitializeOnLoadMethod just started running: {Stopwatch.ElapsedMilliseconds.ToString()}ms , " +
                         $"Thread info: Name: {thisThread.Name}, ID: {thisThread.ManagedThreadId.ToString()}, Priority: {thisThread.Priority}, " +
                         $"IsBackground: {thisThread.IsBackground.ToString()}");
        Thread.Sleep(3000);
        Debug.LogWarning($"<TEST_WARN>: RuntimeInitializeOnLoadMethod just finished running: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }

    private void Awake()
    {
        Thread thisThread = Thread.CurrentThread;
        Debug.LogWarning($"<TEST_WARN>: Awake just started running: {Stopwatch.ElapsedMilliseconds.ToString()}ms , " +
                         $"Thread info: Name: {thisThread.Name}, ID: {thisThread.ManagedThreadId.ToString()}, Priority: {thisThread.Priority}, " +
                         $"IsBackground: {thisThread.IsBackground.ToString()}");
        Thread.Sleep(3000);
        Debug.LogWarning($"<TEST_WARN>: Awake just finished running: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }

    private void Start()
    {
        Thread thisThread = Thread.CurrentThread;
        Debug.LogWarning($"<TEST_WARN>: Start just started running: {Stopwatch.ElapsedMilliseconds.ToString()}ms , " +
                         $"Thread info: Name: {thisThread.Name}, ID: {thisThread.ManagedThreadId.ToString()}, Priority: {thisThread.Priority}, " +
                         $"IsBackground: {thisThread.IsBackground.ToString()}");
        Thread.Sleep(3000);
        Debug.LogWarning($"<TEST_WARN>: Start just finished running: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }

    private void OnEnable()
    {
        Thread thisThread = Thread.CurrentThread;
        Debug.LogWarning($"<TEST_WARN>: OnEnable just started running: {Stopwatch.ElapsedMilliseconds.ToString()}ms , " +
                         $"Thread info: Name: {thisThread.Name}, ID: {thisThread.ManagedThreadId.ToString()}, Priority: {thisThread.Priority}, " +
                         $"IsBackground: {thisThread.IsBackground.ToString()}");
        Thread.Sleep(3000);
        Debug.LogWarning($"<TEST_WARN>: OnEnable just finished running: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }

    private void Update()
    {
        if (!_updateRun)
        {
            Thread thisThread = Thread.CurrentThread;
            Debug.LogWarning($"<TEST_WARN>: Update just started running: {Stopwatch.ElapsedMilliseconds.ToString()}ms , " +
                             $"Thread info: Name: {thisThread.Name}, ID: {thisThread.ManagedThreadId.ToString()}, Priority: {thisThread.Priority}, " +
                             $"IsBackground: {thisThread.IsBackground.ToString()}");
            Thread.Sleep(3000);
            Debug.LogWarning($"<TEST_WARN>: Update just finished running: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
            _updateRun = true;
        }
    }

    private void FixedUpdate()
    {
        if (!_fixedUpdateRun)
        {
            Thread thisThread = Thread.CurrentThread;
            Debug.LogWarning($"<TEST_WARN>: FixedUpdate just started running: {Stopwatch.ElapsedMilliseconds.ToString()}ms , " +
                             $"Thread info: Name: {thisThread.Name}, ID: {thisThread.ManagedThreadId.ToString()}, Priority: {thisThread.Priority}, " +
                             $"IsBackground: {thisThread.IsBackground.ToString()}");
            Thread.Sleep(3000);
            Debug.LogWarning($"<TEST_WARN>: FixedUpdate just finished running: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
            _fixedUpdateRun = true;
        }
    }

    private void LateUpdate()
    {
        if (!_lateUpdateRun)
        {
            Thread thisThread = Thread.CurrentThread;
            Debug.LogWarning($"<TEST_WARN>: LateUpdate just started running: {Stopwatch.ElapsedMilliseconds.ToString()}ms , " +
                             $"Thread info: Name: {thisThread.Name}, ID: {thisThread.ManagedThreadId.ToString()}, Priority: {thisThread.Priority}, " +
                             $"IsBackground: {thisThread.IsBackground.ToString()}");
            Thread.Sleep(3000);
            Debug.LogWarning($"<TEST_WARN>: LateUpdate just finished running: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
            _lateUpdateRun = true;
        }
    }
}
```

The test script used to gather the third set of results for Test 3 is mostly the same as the Test 2 script above, with the following change made to the Public Constructor. This test was to confirm whether the only startup method that runs in a background thread managed by Unity blocks other methods from running while busy with a long job:
```c#
public EngineManager()
{
    Thread thisThread = Thread.CurrentThread;
    if (thisThread.ManagedThreadId == 1)
    {
        Debug.LogWarning($"<TEST_WARN>: EngineManager Constructor just ran in main thread: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
        return;
    }

    Debug.LogWarning(
        $"<TEST_WARN>: EngineManager Constructor just started running in a separate thread: {Stopwatch.ElapsedMilliseconds.ToString()}ms , " +
        $"Thread info: ID: {thisThread.ManagedThreadId.ToString()}");
    Thread.Sleep(3000);
    Debug.LogWarning(
        $"<TEST_WARN>: EngineManager Constructor just finished running in a separate thread: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
}
```

Finally, this test script was used to gather the fourth set of results for Test 4, to what happens if the long running protion of Test 2's code is moved into separate threads:
```c#
public class EngineManager : MonoBehaviour
{
    private bool _updateRun;
    private bool _fixedUpdateRun;
    private bool _lateUpdateRun;
    private static readonly Stopwatch Stopwatch = Stopwatch.StartNew();

    public EngineManager()
    {
        Thread newThread = new Thread(ThreadCode);
        newThread.Start("EngineManager Constructor");
        Debug.LogWarning($"<TEST_WARN>: EngineManager Constructor just ran: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    static EngineManager()
    {
        Thread newThread = new Thread(ThreadCode);
        newThread.Start("EngineManager Static Constructor");
        Debug.LogWarning($"<TEST_WARN>: EngineManager Static Constructor just ran: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
    private static void SubSystemRegistration()
    {
        Thread newThread = new Thread(ThreadCode);
        newThread.Start("SubsystemRegistration");
        Debug.LogWarning($"<TEST_WARN>: SubsystemRegistration just ran: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterAssembliesLoaded)]
    private static void AfterAssembliesLoaded()
    {
        Thread newThread = new Thread(ThreadCode);
        newThread.Start("AfterAssembliesLoaded");
        Debug.LogWarning($"<TEST_WARN>: AfterAssembliesLoaded just ran: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSplashScreen)]
    private static void BeforeSplashScreen()
    {
        Thread newThread = new Thread(ThreadCode);
        newThread.Start("BeforeSplashScreen");
        Debug.LogWarning($"<TEST_WARN>: BeforeSplashScreen just ran: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
    private static void BeforeSceneLoad()
    {
        Thread newThread = new Thread(ThreadCode);
        newThread.Start("BeforeSceneLoad");
        Debug.LogWarning($"<TEST_WARN>: BeforeSceneLoad just ran: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterSceneLoad)]
    private static void AfterSceneLoad()
    {
        Thread newThread = new Thread(ThreadCode);
        newThread.Start("AfterSceneLoad");
        Debug.LogWarning($"<TEST_WARN>: AfterSceneLoad just ran: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    [RuntimeInitializeOnLoadMethod]
    private static void RuntimeInitializeOnLoadMethodDefault()
    {
        Thread newThread = new Thread(ThreadCode);
        newThread.Start("RuntimeInitializeOnLoadMethodDefault");
        Debug.LogWarning($"<TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just ran: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }

    private void Awake()
    {
        Thread newThread = new Thread(ThreadCode);
        newThread.Start("Awake");
        Debug.LogWarning($"<TEST_WARN>: Awake just ran: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }

    private void Start()
    {
        Thread newThread = new Thread(ThreadCode);
        newThread.Start("Start");
        Debug.LogWarning($"<TEST_WARN>: Start just ran: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }

    private void OnEnable()
    {
        Thread newThread = new Thread(ThreadCode);
        newThread.Start("OnEnable");
        Debug.LogWarning($"<TEST_WARN>: OnEnable just ran: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }

    private void Update()
    {
        if (!_updateRun)
        {
            Thread newThread = new Thread(ThreadCode);
            newThread.Start("Update");
            Debug.LogWarning($"<TEST_WARN>: Update just ran for the first time: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
            _updateRun = true;
        }
    }

    private void FixedUpdate()
    {
        if (!_fixedUpdateRun)
        {
            Thread newThread = new Thread(ThreadCode);
            newThread.Start("FixedUpdate");
            Debug.LogWarning($"<TEST_WARN>: FixedUpdate just ran for the first time: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
            _fixedUpdateRun = true;
        }
    }

    private void LateUpdate()
    {
        if (!_lateUpdateRun)
        {
            Thread newThread = new Thread(ThreadCode);
            newThread.Start("LateUpdate");
            Debug.LogWarning($"<TEST_WARN>: LateUpdate just ran for the first time: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
            _lateUpdateRun = true;
        }
    }


    private static void ThreadCode(object data)
    {
        string codePath = data.ToString();
        Debug.LogWarning(
            $"<TEST_WARN>: {codePath} just started running in a separate thread: {Stopwatch.ElapsedMilliseconds.ToString()}ms , " +
            $"Thread info: ID: {Thread.CurrentThread.ManagedThreadId.ToString()}");
        Thread.Sleep(3000);
        Debug.LogWarning($"<TEST_WARN>: {codePath} just finished running in a separate thread: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
}
```