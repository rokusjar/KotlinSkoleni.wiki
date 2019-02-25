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
https://www.youtube.com/watch?v=Uizh2WlJtnk

6. **Mira - issue #9** Exceptions

7. **Marcel** Spring

8. **Marcel** Extensions + Lambda with receiver

inline check if mutilple methods how to handle return if put as separate function
if (user.hasAccess()) {
   return 
}
second option is to write inline fun with labmda as block 
withAccess { user ->
}

fun String?.isPalindrome() = if (this == null) ... else  

extension for method which is already in receiver - see screenshots

scope top level, member, local + context via interface

what is it in java? static method ...

slide example soft assertion

interface LockScope { val lock: Lock }
fun LockScope.lock(block: ...)
lock(timeout {
}

measureWithLog {
   ... any call
}

inline - decompile - closure + return (not possible in Java 8)

break, return, label, continue from lambda
Pcitures/Selection_124.png -132 



9. **Mira - issue #10** Concurrency  
   - SleepSort, @Volalite, withLock, @Synchronized, thread {}

10.  Nullable Types != Optional
   - Optional is wrapper and it has overhead - more messy code and 2 object are used
   - kotlin just compile it to @NotNull a @Nullable - no cost
   - assigment is easy in kotlin val s: Int? = 2
   - in java Optional<Int> s = Optional.of(2) - you have to wrap not directly assign 

And More if we have time

X. Performance
   - build
   - runtime - inline (lambda + ext. function)
   - tailrec
   - null checks are generated 

see more https://medium.com/@altavir/about-good-programmers-good-programs-and-performance-2d7b79a2ab08

In practice, every public function has one static call to Intrinsics.checkParameterIsNotNull() added for each non-null reference argument. These checks are not added to private functions because the compiler guarantees that the code inside a Kotlin class is null safe.
use -Xno-param-assertions compiler option

