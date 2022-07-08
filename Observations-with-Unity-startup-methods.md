## The problem
The usual way of running code in a Unity project is to attach your scripts to a GameObject, then place your code inside either a Start() or Update() method, depending on if you want the code to run once for the lifetime of the GameObject, or once every frame.

The main problem I've observed is that when you start your game, free versions of Unity show a splash screen before showing the game's content. This splash screen also blocks all MonoBehaviour methods from running until the splash screen has finished. Using just those methods means that your game can't do anything in the background while the splash screen is running. The problem is: Is there a way to run code while the splash screen is running?


## The solution
The answer is yes. However, this requires using methods that aren't associated with MonoBehaviour. I'm currently aware of two:

### Constructors
A feature built into C# is a class Constructor. This is a method that runs when an instance of that class is created, and is generally used to populate fields in the class with any data required before any of the class' methods or properties are accessed. However, any code can technically be executed inside a constructor, including invocations of other methods outside the class. Unity runs the Constructor for any script attached to a GameObject in the scene at startup.

### RuntimeInitializeOnLoadMethod Attribute
Another way of executing methods in Unity is through the [RuntimeInitializeOnLoadMethod Attribute](https://docs.unity3d.com/ScriptReference/RuntimeInitializeOnLoadMethodAttribute.html). This is an Attribute you can add to any static method that takes no arguments and which returns nothing. The engine will then execute these methods. This Attribute has an argument that can optionally be used to define the [RuntimeInitializeLoadType](https://docs.unity3d.com/ScriptReference/RuntimeInitializeLoadType.html), which is used to determine when in the program's startup the method executes. 

If the RuntimeInitializeLoadType is left at it's default value, the documentation indicates that the method will be executed after the Awake method. However, if the argument is changed to something else, the method will run at different times.

You may find more info about this Attribute [here](https://uninomicon.com/runtimeinitializeonload).


## Tests
I ran two tests. Both of them involved a test script attached to a GameObject in a test scene at startup. The scripts were tasked with measuring the amount of time taken to run each method. This was accomplished using the StopWatch class assigned to a static field in the test script that started it's timer as soon as the field was populated. Each test also had the script filled with a number of methods. These were: A static Constructor, a public Constructor, a number of static methods that had the RuntimeInitializeOnLoadMethod Attribute attached with their RuntimeInitializeLoadType arguments set to all of its' possible values, and the normal MonoBehaviour methods.

The first test measured how long after the StopWatch was created the above methods executed. The second test also measured the impact of adding a 2.5s Sleep request to each method to measure their impacts on the engine, and if it had an effect on when the other methods executed.

All of these tests were done using Unity 2021.3.5


## Results
### Test 1
These are the results of running the first of the two below scripts.

These are the results from running it in the Editor:
* <TEST_WARN>: EngineManager Static Constructor just ran: 0ms
* <TEST_WARN>: EngineManager Constructor just started running: 4ms
* <TEST_WARN>: EngineManager Constructor just started running: 1921ms
* <TEST_WARN>: SubsystemRegistration just ran: 1928ms
* <TEST_WARN>: AfterAssembliesLoaded just ran: 1930ms
* <TEST_WARN>: BeforeSplashScreen just ran: 1930ms
* <TEST_WARN>: BeforeSceneLoad just ran: 1946ms
* <TEST_WARN>: Awake just ran: 1946ms
* <TEST_WARN>: OnEnable just ran: 1946ms
* <TEST_WARN>: AfterSceneLoad just ran: 2015ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just ran: 2015ms
* <TEST_WARN>: Start just ran: 2026ms
* <TEST_WARN>: FixedUpdate just ran for the first time: 2027ms
* <TEST_WARN>: Update just ran for the first time: 2031ms
* <TEST_WARN>: LateUpdate just ran for the first time: 2032ms


These are the results of the built Windows 64-bit run:
* <TEST_WARN>: EngineManager Static Constructor just ran: 0ms
* <TEST_WARN>: SubsystemRegistration just ran: 2ms
* <TEST_WARN>: AfterAssembliesLoaded just ran: 6ms
* <TEST_WARN>: BeforeSplashScreen just ran: 109ms
* <TEST_WARN>: EngineManager Constructor just started running: 115ms
* <TEST_WARN>: BeforeSceneLoad just ran: 2161ms
* <TEST_WARN>: Awake just ran: 2161ms
* <TEST_WARN>: OnEnable just ran: 2161ms
* <TEST_WARN>: AfterSceneLoad just ran: 2166ms
* <TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just ran: 2166ms
* <TEST_WARN>: Start just ran: 2684ms
* <TEST_WARN>: FixedUpdate just ran for the first time: 2686ms
* <TEST_WARN>: Update just ran for the first time: 2694ms
* <TEST_WARN>: LateUpdate just ran for the first time: 2695ms


One oddity is that the Editor runs the non-static Constructor two times when you enter Play Mode. This Constructor also runs twice any time the Editor recompiles your script. This behaviour does not happen for the built version of the game.

This also seems to indicate that the engine runs the methods in the following order for built versions:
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

The Editor version's timings indicate that (other than the Static and first Public Constructor runs) every method is executed sequentially with no significant delay between them. The Static and first Public Constructor runs probably happen while the Editor is still setting up some things in the game instance, with the rest happening after this is finished.


### Test 2
These are the results of running the second of the two below scripts.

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


These are the results of the built Windows 64-bit run:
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

The results indicate that this happened because each method ran at it's specific time, in the same order as before, and the next method ran only after the previous one finished. they also indicate that these methods either run in Unity's main thread or block the main thread from continuing until finished. 

Otherwise, Unity appears to run almost every single method in the main thread, or at least the Editor runs them in the same thread that the game's environment runs in. The only exception to this rule is the non-static Constructor. The built version runs it once in a separate thread. The Editor runs this non-static Constructor twice. The first happens in the main thread, but the next runs in a separate thread as well. That said, it appears that even though the Constructor was running in a separate thread from the other methods, the engine still waited for the Constructor to finish before executing the next method in the queue (SubsystemRegistration or BeforeSceneLoad).

Unity doesn't give either of the observed threads a name. They are also not background threads, and have a Normal priority. 


## Conclusions
If you need to execute code as soon as possible after the game starts running, put your code in a Static Constructor. Otherwise, I would recommend using a static method with a RuntimeInitializeOnLoadMethod with BeforeSceneLoad argument attached to it. 

Keep in mind that both of these methods will block the main thread until they finish. Because of this, if your code takes more than a few hundred milliseconds to run, it is best to have your chosen method create a thread that will be used to execute your early running code. This will prevent the main thread from being blocked, but will also mean that you won't have access to any part of Unity's API.


## Testing code
I am licensing the code within this heading under the [CC0](https://creativecommons.org/share-your-work/public-domain/cc0/), which effectively means that you can do whatever you want with it. 

This test script was used to gather the first set of results, that test when each method runs in relation to each other:
```c#
public class EngineManager : MonoBehaviour
{
    private bool _updateRun;
    private bool _fixedUpdateRun;
    private bool _lateUpdateRun;
    private static readonly Stopwatch Stopwatch = Stopwatch.StartNew();

    public EngineManager()
    {
        Debug.LogWarning($"<TEST_WARN>: EngineManager Constructor just started running: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    static EngineManager()
    {
        Debug.LogWarning($"<TEST_WARN>: EngineManager Static Constructor just ran: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
    private static void SubSystemRegistration()
    {
        Debug.LogWarning($"<TEST_WARN>: SubsystemRegistration just ran: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterAssembliesLoaded)]
    private static void AfterAssembliesLoaded()
    {
        Debug.LogWarning($"<TEST_WARN>: AfterAssembliesLoaded just ran: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSplashScreen)]
    private static void BeforeSplashScreen()
    {
        Debug.LogWarning($"<TEST_WARN>: BeforeSplashScreen just ran: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
    private static void BeforeSceneLoad()
    {
        Debug.LogWarning($"<TEST_WARN>: BeforeSceneLoad just ran: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterSceneLoad)]
    private static void AfterSceneLoad()
    {
        Debug.LogWarning($"<TEST_WARN>: AfterSceneLoad just ran: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }
    
    [RuntimeInitializeOnLoadMethod]
    private static void RuntimeInitializeOnLoadMethodDefault()
    {
        Debug.LogWarning($"<TEST_WARN>: RuntimeInitializeOnLoadMethodDefault just ran: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }

    private void Awake()
    {
        Debug.LogWarning($"<TEST_WARN>: Awake just ran: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }

    private void Start()
    {
        Debug.LogWarning($"<TEST_WARN>: Start just ran: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }

    private void OnEnable()
    {
        Debug.LogWarning($"<TEST_WARN>: OnEnable just ran: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
    }

    private void Update()
    {
        if (!_updateRun)
        {
            Debug.LogWarning($"<TEST_WARN>: Update just ran for the first time: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
            _updateRun = true;
        }
    }

    private void FixedUpdate()
    {
        if (!_fixedUpdateRun)
        {
            Debug.LogWarning($"<TEST_WARN>: FixedUpdate just ran for the first time: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
            _fixedUpdateRun = true;
        }
    }

    private void LateUpdate()
    {
        if (!_lateUpdateRun)
        {
            Debug.LogWarning($"<TEST_WARN>: LateUpdate just ran for the first time: {Stopwatch.ElapsedMilliseconds.ToString()}ms");
            _lateUpdateRun = true;
        }
    }
}
```

This code was used to test if a startup method that takes a long time to run blocks other methods from running, as well as identify which threads are being used to run them:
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