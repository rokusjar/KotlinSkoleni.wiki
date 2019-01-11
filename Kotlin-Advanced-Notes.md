## Agenda

1. **Vita - ???** - Helpful extensions
   - String not need StringUtils anymore
   - io stream - use { } for all Closeable, File.readBytes
   - measureNanoTime, measureTimeMillis
   - priklady + TODO tasky

2. **Mira - issue #5** - interop - java calling kotlin 
   - @JvmStatic, @JvmField, @JvmOverload,...

3. **Vita - issue #6** Collections
   - any, none, all
   - first, last, filter, find, map, flatMap, partition, sortBy, count, zip. distinct, groupBy, associateBy (only if key is unique otherwise use groupBy)
   - Why asSequancial()

4. **Mira - issue #7** Apply, let, run, also, with in more details 
   - priklady + kdy pouzit ktery podrobneji

   Notes:

   - no performance overhead since all are inlined, no impact on method call stack
   - Inline - don't overuse - only short functions, remember that java Hotspot is doing also inlining during runtime

5. **Marcel** Spring

6. **Marcel** Extensions + Lambda with extension

7. **Marcel** Concurrency  
   - SleepSort, @Volalite, withLock, @Sycnhronized, thread {}

More

8. Nullable Types != Optional
   - Optional is wrapper and it has overhead - more messy code and 2 object are used
   - kotlin just compile it to @NotNull a @Nullable - no cost
   - assigment is easy in kotlint val s: Int? = 2
   - in java Optional<Int> s = Optional.of(2) - you have to wrap not directly assign 

