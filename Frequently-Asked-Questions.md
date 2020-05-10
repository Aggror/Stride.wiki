# Getting Started Questions

* [How to create a mesh in code?](https://gamedev.stackexchange.com/questions/182379/how-to-create-a-mesh-in-code)

# Detailed Stride Engine Questions

**Stride is entirely C#, which has a garabage collector, how is that fast?!?!?**

The performance of executing C# code is, for most things, pretty close to C++ these days. Garbage Collection does not dramatically affect the speed at which C# code performs calculations. However, it does create periodic "stop-the-word" garbage collection pauses. 

These days many (though not all) games and game engines have some Garbage Collection in their scripting system, whether C#, Javascript, Lua, or something else. When a Garbage Collector is employed, one of the best ways to do this is to keep the amount of data in the garbage collected heap very very small, to keep collection pauses very small. There is quite a bit written about this topic in the [Unity Automatic Memory Management](https://docs.unity3d.com/Manual/UnderstandingAutomaticMemoryManagement.html) documentation. 

In Stride, however, the entire engine is written in C#. This does put more data in the managed heap, and puts more pressure on the Garbage Collector. In many cases this doesn't matter much. Stride loads asset data, such as vertex-buffers, index-buffers, and textures, into data-blocks managed by graphics APIs. The dynamic memory allocated during that loading process is short lived, and the long lived data is not in the managed heap. However, in other cases, such as the scene graph itself, data is longer lived. This doesn't trigger a large pause as long as that dataset is stable. However, if that data causes notable churn in the long-lived dataset, this can cause larger GC pauses in Stride then you might see in an engine which keeps this data in an unmanaged heap. 

The tradeoff here is rapid development and memory safety vs absolute pause free performance. If you want absolute pause-free-performance....

While it's not related to the garbage collector, one of the larger performance gaps between C# and C++ is the cost of memory-safety in array access. In C++, there is no bounds checking, and array access is free to read the wrong memory, or write off the end of the array. C# is memory safe, meaning you are never allowed to access memory outside an array's allocated size. This comes at the cost of additional bounds checks during individual array accesses. These costs can be especially bad inside inner loops. If an array is iterated with a loop, the runtime can automatically hoist the bounds check and perform it only once for the loop, so keep this in mind. 


**Why does Garbage Collection cause pauses, and how do we avoid them?**

The main strategies to avoid pauses affecting gameplay are to (a) minimize how often they occur, and (b) minimize how long they last. 

The C# runtime has technology, like [Generational Garbage Collection](https://en.wikipedia.org/wiki/Tracing_garbage_collection#Generational_GC_(ephemeral_GC)) to minimize the size of most GC pauses. And the Windows CLR puts "large data objects" (like a byte array) into a separate heap area, so they are not swept by the garbage collector. However, avoiding pauses does require some careful thought and design by the engine and applications as well. It's best if most dynamic data is short lived. It's also helpful to minimize the amount of dynamically allocated data each frame. For example, using stack-allocated structs reduces pressure on the garbage collector. 

For applications where there is notable dynamic data which must be relatively long lived (on the order of minutes), this data will eventually trigger the dreaded "full heap stop-the-world GC". For example, a terrain streaming system for a very large world, will load terrain patches as a player walks around. Each patch lives long enough to make it into the old-generation-heap, but then gets released. Eventually this will fill up the old-generation and trigger a full-GC. One solution to this situation is to use reusable data-buffers for the terrain patch data. When a terrain patch goes out of scope, rather than releasing the buffer to the GC, the buffer is put back onto a free-list of available buffers to use for a new terrain patch. This is similar to the way kernels manage a reusable list of network data buffers. 

> Note: There are low-to-no-pause garbage collectors (like [C4 by Azul Zing](https://www.azul.com/resources/azul-technology/azul-c4-garbage-collector/)), but so far they are targeted at server applications, not clients and games.

**I need to do some 3d math, but I'm so confused, help!**

This writeup on [Coordinate Systems in 3D Computer Graphics - Google Slides](https://docs.google.com/presentation/d/14rxW-qZ0ZwDIppdc_4uGGYc_Fdm10NbYLMXOKGZ-BCg/edit#slide=id.g44db697d3_26) can help. 

# More Questions? 

Ask on our [Q&A Tag on gamedev stackexchange](https://gamedev.stackexchange.com/questions/tagged/stride), and if something seems FAQ worthy, include it here.