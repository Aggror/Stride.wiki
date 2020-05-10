
**Stride is entirely C#, which has a garabage collector, how is that fast?!?!?**

The performance of executing C# code is, for most things, pretty close to C++ these days. Garbage Collection does not dramatically affect the speed at which C# code performs calculations. However, it does create periodic "stop-the-word" garbage collection pauses. 

For some types of games, typically those with static levels, one can avoid GC pauses in any engine, by avoiding churn in relatively long-lived objects. 

However, If you want to write a game that never ever pauses, use an all C++ engine, and write all game code in C++, such as Unreal with all C++. If you want to have safe easy scripting, and maybe have occasional small pauses, use a C++ engine with garbage collected scripting and keep the heap very small - such as Unity C#, or perhaps Lua or V8 scripting in Unreal. However, these C++ engine codebases are either closed (like Unity) or hard to work work with (like Unreal). If you want to have an easy to work with, memory safe codebase, and great rapid development, then Stride may be the answer, though it might pause a little more. 

Perhaps the bigger performance cost of Stride using C# is the cost of memory safety. C++ will let you clobber memory by accessing past the end of an array. C# prevents this, but the cost is extra bounds checking. The best way to avoid this cost in C# code is to use loop iteration over arrays, so the C# runtime can hoist the bounds checking out of the loop body. These days, however, the raw throughput of engines is increasingly dictated by threading and parallelization onto multi-core.

> Note: There are low-to-no-pause garbage collectors, but so far they are targeted at server applications, not clients and games. See the Java [C4 GC by Azul Zing](https://www.azul.com/resources/azul-technology/azul-c4-garbage-collector/) and the Google-Go low pause collector in [Getting to Go: The Journey of Go's Garbage Collector - The Go Blog](https://blog.golang.org/ismmkeynote). 
> 
> Also check out [Analysing Pause times in the .NET GC](https://mattwarren.org/2017/01/13/Analysing-Pause-times-in-the-.NET-GC/). This is for a server application, but much of the analysis is relevant to any application.

**Wait what? Unity has Garbage Collection Pauses?**

Yes. These days many (though not all) games and game engines have some Garbage Collection in their scripting system, whether C#, Javascript, Lua, or something else. And any time a garbage collector is used there can be pauses. There is quite a bit written about this topic in the [Unity Automatic Memory Management](https://docs.unity3d.com/Manual/UnderstandingAutomaticMemoryManagement.html) documentation. 

Unity is a C++ engine with a C# (or JS) scripting environment. Stride, however, is mostly C# even for the engine. This does put more data in the managed heap, and puts more pressure on the Garbage Collector. In some cases this doesn't matter much. Stride loads asset data, such as vertex-buffers, index-buffers, and textures, into data-blocks managed by graphics APIs. The dynamic memory allocated during that loading process is short lived, and the long lived data is not in the managed heap. However, in other cases, such as the scene graph itself, data is longer lived. This doesn't trigger a GC pause while the scene graph is stable. However, if there is churn, it can trigger a full heap GC, which is likely to be a longer pause in Stride that games with less managed data (like Unity) or no managed data (like Unreal with no GC scripting). 

**How do we minimize GC pauses in our games?**

Whenever garbage collection is involved, the goal is to avoid user-visible-pauses affecting gameplay. The main strategies for doing this are to (a) minimize how often they occur, and (b) minimize how long they last. 

The C# runtime has technology, like [Generational Garbage Collection](https://en.wikipedia.org/wiki/Tracing_garbage_collection#Generational_GC_(ephemeral_GC)) to minimize the size of most GC pauses. And the Windows CLR puts "large data objects" (like a byte array) into a separate heap area, so they are not swept by the garbage collector. However, avoiding pauses does require some careful thought and design by the engine and applications as well. It's best if most dynamic data is short lived. It's also helpful to minimize the amount of dynamically allocated data each frame. For example, using stack-allocated structs reduces pressure on the garbage collector. 

For applications where there is notable dynamic data which must be relatively long lived (on the order of minutes), this data will eventually trigger the dreaded "full heap stop-the-world GC". For example, a terrain streaming system for a very large world, will load terrain patches as a player walks around. Each patch lives long enough to make it into the old-generation-heap, but then gets released. Eventually this will fill up the old-generation and trigger a full-GC. One solution to this situation is to use reusable data-buffers for the terrain patch data. When a terrain patch goes out of scope, rather than releasing the buffer to the GC, the buffer is put back onto a free-list of available buffers to use for a new terrain patch. This is similar to the way kernels manage a reusable list of network data buffers. 
