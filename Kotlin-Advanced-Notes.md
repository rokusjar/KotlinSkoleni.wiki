## Agenda

1. **Vita - issue #8** - Helpful extensions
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

5. Type model - Any, Unit, Nothing

6. Exceptions

7. **Marcel** Spring

8. **Marcel** Extensions + Lambda with receiver

9. **Marcel** Concurrency  
   - SleepSort, @Volalite, withLock, @Synchronized, thread {}

10.  Nullable Types != Optional
   - Optional is wrapper and it has overhead - more messy code and 2 object are used
   - kotlin just compile it to @NotNull a @Nullable - no cost
   - assigment is easy in kotlint val s: Int? = 2
   - in java Optional<Int> s = Optional.of(2) - you have to wrap not directly assign 

And More if we have time

X. Performance
   - build
   - runtime - inline (lambda + ext. function)
   - tailrec
   - null checks are generated 
In practice, every public function has one static call to Intrinsics.checkParameterIsNotNull() added for each non-null reference argument. These checks are not added to private functions because the compiler guarantees that the code inside a Kotlin class is null safe.
use -Xno-param-assertions compiler option

