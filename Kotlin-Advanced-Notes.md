Kotlin Advanced Notes

book - https://www.packtpub.com/application-development/programming-kotlin

https://github.com/eugenp/tutorials/tree/master/core-kotlin


java calling Kortlin for Extension function - no need duplication with StringUtils classes
import kotlin.text.StringsKt;
StringsKt.capitalize(day)


How to use constructor (var/val, private, init, @JvmOverload )

Why asSequancial() 
example list.filter { it.heavyComputation() == 2 }. firstOrNull()


lamba + inline + return@
Unlike Java, the variables captured in the closure can be modified:
var sum = 0
ints.filter { it > 0 }.forEach {
    sum += it
}
print(sum)


Performance
https://sites.google.com/a/athaydes.com/renato-athaydes/posts/kotlinshiddencosts-benchmarks

VISIBILITY
https://medium.com/mindorks/kotlin-for-android-developers-visibility-modifiers-8d8a3b84d298


Extension 

- for property
val Int.bd : BigDecimal                           
     get() = BigDecimal(this)
- kde si davat pozor - overloading, overriding - TODO
- in scope with taking field from 
- for Companion object
- for null -fun String?.count() = if (this == null) ....
- buducnost pro annotation processory
fun withScope(block: Scope.() -> Unit) {
    Scope().block()
}
class Scope {
    fun Int.tripple() = this * 3
}
interface Scope {
    fun Int.tripple() = this * 3
}

fun main(args: Array<String>) {
    withScope {
        3.tripple()
    }
    // 3.tripple() does not compile and no suggestion
}
volani z Javy - new Scope().tripple(3)


https://www.infoq.com/articles/intro-kotlin-java-developers


https://www.androidauthority.com/kotlin-extension-functions-811170/

https://medium.com/@michasmutkiewicz/switching-from-java-to-kotlin-5-exciting-features-for-android-developers-49ce712a546?source=email-5dd4a3c32adb-1542356987029-digest.reader------2-59------------------275245b0_48e4_4177_95ec_635a42455052-1&sectionName=top

https://medium.com/the-fabulous/kotlin-extension-methods-generation-15b5e6499dc8

Delagating

Sealed Classes

Spring 
- maven plugin, 
- how Inject,  
- JPA Entiry (no default construction thx to kolin maven plugin ext)
- @value issue with escape - https://docs.spring.io/spring/docs/5.0.0.BUILD-SNAPSHOT/spring-framework-reference/kotlin.html#injecting-configuration-properties

if spring.xml - use @JvmOverloads constructor and var
class JpegRawToWebpService @JvmOverloads constructor(
        private val context: IAppContext,
        var group: String = "convert",
        var quality: Int = 85,
        var timeout: Int = AbstractThumbnailsTask.DEFAULT_TIMEOUT,
        var priority: Int = 200
) {


Type system in Kotlin

https://www.kotlindevelopment.com/typical-kotlin/

Destructuring Declarations

https://www.kotlindevelopment.com/destructuring-declarations/


