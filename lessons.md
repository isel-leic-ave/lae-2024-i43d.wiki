**Lessons:**
* _26-02-2024_ - [Lesson 01 - Introduction and Modern VMs, e.g. JVM, Node](#aula-01)
* _26-02-2024_ - [Lesson 02 - Metadata, Classpath and Java Type System introduction](#aula-02)
* _27-02-2024_ - [Lesson 03 - Members and static vs instance (non-static)](#aula-03)
* _04-03-2024_ - [Lesson 04 - Boxing and Unboxing](#aula-04)
* _04-03-2024_ - [Lesson 05 - Nested, Inner, Abstract classes, Virtual Methods](#aula-05)
* _05-03-2024_ - [Lesson 06 - Anonymous Types](#aula-06)
* _11-03-2024_ - [Lesson 07 - Kotlin to Java type system](#aula-07)
* _11-03-2024_ - [Lesson 08 - Object declarations](#aula-08)
* _12-03-2024_ - [Lesson 09 - Kotlin Reflection](#aula-09)
* _18-03-2024_ - [Lesson 10 - KClass, KType and classifier](#aula-10)
* _18-03-2024_ - [Lesson 11 - NaiveMapper](#aula-11)
* _19-03-2024_ - [Lesson 12 - Annotations](#aula-12)
* _26-03-2024_ - Lesson 13 - Lab 01 - Trab 1
* _26-03-2024_ - Lesson 14 - Lab 02 - Trab 1
* _27-03-2024_ - [Lesson 15 - Reflect Generics](#aula-14)
* _08-04-2024_ - Lesson 16 - Lab 03 - Trab 1
* _08-04-2024_ - Lesson 17 - Lab 04 - Trab 1
* _09-04-2023_ - [Lesson 18 -  Reflection Exercises](#aula-18)
* _15-04-2023_ - [Lesson 19 -  Bytecode](#aula-19)
* _15-04-2023_ - [Lesson 20 -  Metaprogramming and Cojen Maker](#aula-20)
* _16-04-2023_ - [Lesson 21 -  NaiveMapper Dynamic](#aula-21)
* _22-04-2024_ - Lesson 22 - Lab 05 - Trab 2
* _22-04-2024_ - Lesson 23 - Lab 06 - Trab 2
* _23-04-2023_ - [Lesson 24 - Benchmarking](#aula-24)
* _29-04-2024_ - Lesson 25 - Lab 07 - Trab 2
* _29-04-2024_ - Lesson 26 - Lab 08 - Trab 2
* _06-05-2023_ - [Lesson 27 - Sequences](#aula-27)
* _06-05-2023_ - [Lesson 28 - Lazy processing, generators and `yield` operator](#aula-28)
* _07-05-2023_ - [Lesson 29 - Exercises with lazy sequences](#aula-29)
* _13-05-2024_ - Lesson 30 - Lab 08 - Trab 3
* _13-05-2024_ - Lesson 31 - Lab 09 - Trab 3
* _14-05-2024_ - [Lesson 32 - Deconstructing yield](#aula-32)
* _20-05-2024_ - [Lesson 33 - Suspend Functions](#aula-33)
* _20-05-2024_ - [Lesson 34 - Lazy Iterator Builder with Suspend Functions](#aula-34)
* _21-05-2024_ - Lesson 35 - Lab 10 - Trab 3
* _27-05-2024_ - [Lesson 36 - Garbage Collector](#aula-36)
* _27-05-2024_ - [Lesson 37 - Closeable](#aula-37)
* _28-05-2024_ - [Lesson 38 - Cleaner](#aula-38)

***

## <a name="aula-01">Lesson 01 - Introduction and Modern VMs, e.g. JVM, Node</a>

* Bibliography and Lecturing methodology: github and slack.
* Tools: `javac`, `javap`, `kotlinc`, JDK 17 and `gradle`.
* Program outline in 3 parts:
  1. Java Type System and Reflection;
  2. Metaprogramming and Performance;
  3. Lazy processing.
* Project in 3 parts according to program outline.
* _Managed Runtime_ or _Execution Environment_ or informally _virtual machine_ (VM) or _runtime_.
* _Execution Environment_ includes:
  * Compiler,
  * Programming languages,
  * Standard libraries,
  * Dependency manager (e.g. gradle, maven)
  * Central Repository (e.g. Maven Central Repository, Nuget, NPM, etc)
* Examples of languages targeting JVM: Java, kotlin, Scala, Clojure.
* Examples of languages targeting Node: JavaScript, TypeScript, Kotlin.
* JVM runs `.class` files with **bytecode**
* JVM translates **bytecode** to machine code (e.g. IA-32, AMD64, etc depending of the CPU) 
* In Javascript ecosystem modules are deployed in source code i.e. Javascript.
* Distinguish between Programming Language `<versus>` VM

## <a name="aula-02">Lesson 02 - Metadata, Classpath and Java Type System introduction</a>

* One file `.class` for each _class_ definition
* **Metadata**:
  * _data that provides information about other data_
  * In a `.class` the metadata provides a **description** and **structure** of a **Type**.
* Using javap -c -p AppKt.class to inspect **metadata** and **bytecode** definition of class `AppKt`
* CLASSPATH
  * e.g. `-cp . - local folder`
  * e.g. `-cp '.:~/JetBrains/IntelliJIdea2022.2/plugins/Kotlin/lib/*'`
  * (for windows use ; rather than :)
***
* _Type System_ - Set of **rules** and principles that specify how types are **defined** and **behave**.
* Two kinds of types: **Primitive** and **Reference** types.
* Classes have **Members**
* **Members** may be: _Fields_ or _Methods_.
* There are **NO properties** in Java Type System.
* Using `javap -p Person.class` to inspect **metadata**
* The **fully qualified name** of a class includes its _package name_.
* **Constructor** is a method with the name `<init>` returning void.

## <a name="aula-03">Lesson 03 - Members and static vs instance (non-static)</a>

* Member access syntax: `Receiver.Member`.
* The **Receiver** is the target of the member access and it is a **Type** (for static members) or an **Object** (for non-static/instance members).
* JOL - _Java Object Layout_:
  * `java -cp .;jol-cli-0.17-full.jar org.openjdk.jol.Main estimates <classqualifiedname>`
  * (linux replace `;` by `:` on `-cp` (_classpath_))
* **Object header** = **mark word** (used for hash, locks, GC, etc) + **class word** (class-specific metadata).
* Fields alignment, reorder and padding gap.

## <a name="aula-04">Lesson 04 - Boxing and Unboxing</a>

* **Static initializer**: initializes static fields.
* **Immutable** values: 
  * **constant** value calculated at **compile time**, e.g. Kotlin `const`
  * **immutable**,  yet dynamically initializable
* **_Boxing_** and **_Unboxing_**.
* _Boxing_ : `<Wrapper>.valueOf(value)`
  1. Heap allocation
  2. Object header initialization
  3. Copy value
* _Unboxing_: `<Wrapper Instance>.<primitive>Value()`, e.g. `nr.intValue()`

## <a name="aula-05">Lesson 05 - Nested, Inner, Abstract classes, Virtual Methods</a>

* **Nested** classes.
* **Inner** classes: non-static in Java or `inner` in Kotlin.
* **Abstract** classes cannot be directly instantiated.
* **Interfaces** represent **abstract** types that cannot be instantiated too.
* **Override** 
* Names **collision** and Member access ambiguity
* Methods call **resolution**: Fields, Methods, and Virtual Methods.

## <a name="aula-06">Lesson 06 - Anonymous Types</a>

* **Anonymous Classes** in Java
* **Object Expressions** in Kotlin
* Resulting types from compilation

## <a name="aula-07">Lesson 07 - Kotlin to Java type system</a>

* Homework 2 - virtual and non-virtual methods.
* Kotlin Class Members
* Analyzing Kotin properties in JVM.
* **There are NO properties in Java Type System**.
* A Kotlin property may generate:
  * Backing field
  * Getter, i.e. function `get...` -- called with `invoke...` bytecode.
  * Setter, i.e. function `set...` (if defined with `var`).
* Top-level declarations
* Extension functions

## <a name="aula-08">Lesson 08 - Object declarations</a>

* Singleton design pattern
* `object` keyword:
  * private constructor
  * Singleton instance in static INSTANCE field;
* **companion object** -  specific type of object declaration associated with its owner class.
***
* Function Types
* Kotlin compiler generates an _anonymous class: that implements the interface aligned with the respective function type.

## <a name="aula-09">Lesson 09 - Kotlin Reflection</a>

* **Reflection**  _object oriented_ API for _metadata_
* **Reflection** `--->` _metadata_ `--->` **Type System**
* **Type System**: _types have members_
* **Kotlin Reflection API**: `KClass` `----->*` `KCallable`
  * An instance of `KClass` may represent a **type** in Kotlin.
  * An instance of `KCallable` may represent a **member** in Kotlin.
* `KCallable` base type of `KFunction` and `KProperty`
* `KProperty` and `KMutableProperty`
* `KCallable` `----->*` `KParameter`
* `KFunction` properties: `name`, `type`, `parameters` and `instanceParameter`.
* `KParameter` property `kind`: `INSTANCE` versus `EXTENSION_RECEIVER`
* `KParameter` property `isOptional`
* `KClass`::`createInstance()`
* `KFunction`::`call()`

<a href="http://yuml.me/isel/preview/kotlin-reflect"><img src="https://yuml.me/isel/kotlin-reflect.svg"></a>

## <a name="aula-10">Lesson 10 - KClass, KType and classifier</a>

* To directly reference a `KType`, we use the `typeOf` function:
  * e.g. `func.returnType != typeOf<Unit>()`
* `KType` holds information about nullability and type arguments.
* `KType` properties: `isMarkedNullable`, `arguments`, and `classifier`.
  * `arguments` provide information about the type arguments (i.e. `List<KType>`)
  * `classifier` provides a reference to the associated class (i.e. `KClassifier`).
     * `KClassifier` is the base type of `KClass`
***
* Implement an utility extension `Appendable.log(obj:Any)`
* `isAccessible` - Provides a way to suppress JVM access checks for a callable.
* Test with Kotlin domain classes and Java domain classes
* `Appendable.logGetters(obj:Any)` in Kotlin to inspect Java getters:
  * methods with prefix `get`
  * a single argument corresponding to the instance parameter
  * return type different from `Unit`:
  * e.g. `m.returnType.classifier != Unit::class`

## <a name="aula-11">Lesson 11 - NaiveMapper</a>

* `NaiveMapper`, takes inspiration from libraries like `AutoMapper` or `MapStruct`:
  * Simplify the process of mapping data between objects of different types by
    copying values from properties of one object to corresponding properties of
    another object.
  * Offers an extension function like `Any.mapTo(dest: KClass<*>): Any `
* 1st version - through mutable properties (i.e. `KMutableProperty`):
  * The destination type must have a parameterless constructor
  * The source and destination properties share the *same name and type*
  * The destination properties are *mutable*
* 2nd version - through constructor parameters:
  * Call constructor via: `fun call(vararg args: Any?): R`

## <a name="aula-12">Lesson 12 - Annotations</a>

* 3rd version - avoid Reflect on mapping function:
  * `NaiveMapper<T : Any>(val srcKlass: KClass<*>, val destKlass: KClass<T>)`:
     * Look for matching properties once in initalization
  * `fun mapFrom(source: Any): T` - instantiate `destKlass` with values from `source`
***
* **Annotations** in the JVM are a **form of metadata** that can be added to Java classes, methods, fields, and other program elements.
* **Annotations** are **strongly typed**
* Each annotation inherits from `java.lang.annotation.Annotation`
* E.g. JUnit annotation `@Test` corresponds to the following type:
```java
public interface org.junit.Test extends java.lang.annotation.Annotation{...}
```
* Kotlin Reflect API on annotations:
  * `annotations: List<Annotation>`
  * `findAnnotation<T>(): T`
  * `hasAnnotation<T>(): Bool`
* When a Kotlin member generates multiple Java members, there are multiple potential locations.
* Use **site target** to explicitly specify the destination location within the metadata:
  * e.g. `@property:MapProp("from") val country: String`
* Specify the allowed elements with the `@Target` annotation.
* Enhance `NaiveMapper` to map properties to parameters with different name through the annotation `@MapProp`

## <a name="aula-15">Lesson 15 - Reflect Generics</a>

* `NaiveMapper`recursive mapping complex type properties with auxiliary
`NaiveMapper` instances.
* Mapping instances of `List`
* E.g. from a property of type `List<Song>`
  * `prop.returnType.classifier` is `List::class`
  * `prop.returnType.arguments[0].type` is `typeOf<Song>`
  * `prop.returnType.arguments[0].type.classifier` is `Song::class`

## <a name="aula-18">Lesson 18 -  Reflection Exercises</a>

* `fun KClass<*>.isSubclassOf(base: KClass<*>): Boolean`
* `fun KClass<*>.isSuperclassOf(derived: KClass<*>): Boolean`

1. You have to develop a `ComparerOrder<T : Any>(klass: KClass<T>)` that implements
   [`Comparator`](https://docs.oracle.com/javase/8/docs/api/java/util/Comparator.html)
   and it is able to compare instances of type represented by `klass`, according
   to the properties which are **both**: `Comparable` and annotated with
   `Comparison`.
   Notice that you should compare respecting the order specified in annotation.
   Example:

<table>
<tr>
<td>

```kotlin
class Student (
  @Comparison(2) val nr:Int,
  val name: String,
  @Comparison(1) val nationality: String,
)
```

</td>
<td>

```kotlin
val s1 = Student(12000, "Ana", "pt")
val s2 = Student(14000, "Ana", "pt")
val s3 = Student(11000, "Ana", "en")
val cmp = ComparerOrder(Student::class)
assertTrue { cmp.compare(s1, s2) < 0 } // same nationality and 12000 is < 14000
assertTrue { cmp.compare(s2, s3) > 0 } // “pt” is > “en”
```

</td>
</tr>
</table>

2. You have to develop a `Comparer<T : Any>(klass: KClass<T>)` that implements
   [`Comparator`](https://docs.oracle.com/javase/8/docs/api/java/util/Comparator.html)
   and it is able to compare instances of type represented by `klass`, according
   to the properties which are: `Comparable` **OR** annotated with
   a `Comparison` that specifies a `Comparator` for that property,
   according to the following example:
   
<table>
<tr>
<td>

```kotlin
class Person(
  val id: Int,
  val name: String,
  @Comparison(cmp = AddressByRoad::class) val address: Address,
  @Comparison(cmp = AccountByBalance::class) val account: Account) {
}

class AccountByBalance : Comparator<Account>{
  override fun compare(o1: Account, o2: Account): Int {
    return o1.balance.compareTo(o2.balance);
  }
}

class AddressByRoad : Comparator<Address> {
  override fun compare(o1: Address, o2: Address): Int {
    return o1.road.compareTo(o2.road)
  }
}
```

</td>
<td>

```kotlin
val p1 = Person(11000, "Ana", Address("Rua Amarela", 24), Account("FD3R", 9900))
val p2 = Person(11000, "Ana", Address("Rua Rosa", 24), Account("8YH5", 9900))
val p3 = Person(11000, "Ana", Address("Rua Rosa", 24), Account("JK2E", 100))
val p4 = Person(11000, "Ana", Address("Rua Rosa", 97), Account("BFR5", 100))
val p5 = Person(17000, "Ana", Address("Rua Rosa", 97), Account("BFR5", 100))
val cmp = Comparer<Person>(Person::class)

assertTrue { cmp.compare(p1, p2) < 0 } // Rua Amarela is < Rua Rosa
assertTrue { cmp.compare(p2, p3) > 0 } // 9900 is > 100
assertEquals(0, cmp.compare(p3, p4))   // All properties are equal
assertTrue { cmp.compare(p4, p5) < 0 } // 11000 is < 17000
```

</td>
</tr>
</table>

## <a name="aula-19">Lesson 19 -  Bytecode</a>

* Evaluations Stack
* Local variables and Arguments
* Constant Pool
* 16-bit index into the constant pool
* Load and store opcodes
* Shortcut opcode forms
* Arithmetic
* Execution Flow
* **Reference Types** are _instantiated_ in bytecode with:
  * `new` - _Allocates_ storage on Heap, initializes space and the object's header, and returns the reference to newbie object.
  * `invokespecial` - Call to class `<init>` method (corresponding to constructor).
* Instantiating a refence type, e.g. `Student(765134, "Ze Manel")` may produce in bytecode:
```
new           #8   // class Student
dup                // duplicates the value on top of the stack
...                // One load (push) for each parameter of <init> (constructor)
invokespecial #14  // Method Student."<init>"
```

## <a name="aula-20">Lesson 20 -  Meta-programming and Cojen Maker</a>

* Introduction to Metaprograming and dynamic code generation;
* Cojen Maker API: `ClassMaker`, `MethodMaker`, `FieldMaker`
* `finish(): Class`, `finishTo(OutputStream)`

## <a name="aula-21">Lesson 21 -  DynamicMapper with Cojen Maker</a>

* New Dynamic Mapper that suppresses Reflect on:
  1. Getting properties from source object
  2. Instantiating the target class
* Common base interface for `NaiveMapper` and Dynamic Mappers:
  * `interface Mapper<T> { fun mapFrom(source: Any): T }`
* **NOTE**:
  * There is a **single** `NaiveMapper` class using Reflect
  * There are **different** Mapper classes dynamically generated for each pair `srcKlass to destKlass`
* Each Dynamic Mapper has a different implementation of `mapFrom`.
***
Java Reflect `<interop>` Kotlin Reflect:
* Annotation `@JvmOverloads` -- Instructs the Kotlin compiler to generate overloads for a function that substitute default parameter values.
* `javac -parameters` - Generates metadata for reflection on method parameters.
  * Gradle : `tasks.compileKotlin { kotlinOptions { javaParameters = true } }`

## <a name="aula-24">Lesson 24 - Benchmarking</a>

* Benchmark - assess the relative performance
* Benchmark **!=** Unit Tests
* A naif approach - direct measurement, e.g.
  * `measureTimeMillis {  logger.log(Student(...)) }.also { println("logger.log() took $it millis"); }`
* Some Problems: 
  1. Mixing domain instantiation (i.e. `Student`) with operation execution `logger.log()`.
  1. First execution includes Jitter overhead and misses optimizations.
  1. Milliseconds could not be accurate  enough.
  1. IO may be orders of magnitude slower than `log` operation itself
  1. IDE (e.g. InteliJ) may induce other overheads.
  1. Absolute results in milliseconds may vary on different hardware environments. 
  1. `System.currentTimeMillis()` includes a System call with implicit overhead.
  1. Garbage Collector may degrade performance  
* Minimize side effects: 
  1. Remove domain instantiation from operation measurement 
  1. Include warm-up => Optimizations may improve performance 
  1. Measure the total execution of several iterations rather than several measurements of single executions.
  1. Avoid IO => Mocking IO 
  1. Avoid extra tools such as IDE (e.g. InteliJ), gradle, or other => run directly on VM (e.g. `java`)
  1. Baseline => How much can we improve performance?
  1. _same as 3._
  1. GC => Run several iterations and discard most divergent results.
* JMH - Java Microbenchmark Harness.
* Benchmark tests annotated with `@Benchmark`.
* [JMH Gradle Plugin](https://github.com/melix/jmh-gradle-plugin)
* `gradlew jmhJar`
* `java -jar <path to JAR> -f 1 -wi 4 -i 4 -w 2 -r 2 -tu ms`:
  * `-f` - forks
  * `-wi` - warm-up iterations
  * `-i` - iterations
  * `-w` - each warm-up iteration duration
  * `-r` - each iteration duration
  * `-tu` - time unit

## <a name="aula-27">Lesson 27 - Sequences</a>

* [**Collection Pipeline**](https://martinfowler.com/articles/collection-pipeline/) -
  "_organize some computation as a sequence of operations which compose by taking
  a collection as output of one operation and feeding it into the next._"
* Advantages: 
  * Composability
  * Expressivity/Readability
  * Extensibility
* Alternative pipelines idioms:
  * e.g. **method chaining**: 
    * `students.filter(...).map(...).distinct(...).count()`
  * e.g. **nested function**:
    * `(count(remove-duplicates(mapcar #'map-function(remove-if-not ...))))`
* Collection pipeline: 
  * `Data Source` `-->` `Intermediate Operation*` `-->` `Terminal Operation`
  * May have many _intermediate operations_.
  * After the _terminal operation_ we cannot chain any  intermediate operation.
* May distinguish by:
  * **Idiom** of combining functions: _method chain_ versus _nested functions_
  * API methods **names**: e.g. `filter`, `drop`, `reduce`, etc versus `where`, `skip`, `fold`, etc (in Dart)
  * **Eager** versus **Lazy**, e.g. JavaScript **Array** methods versus Java `java.util.stream`
***
* **Query Example**: `Distinct weather descriptions in rainy days`.
```kotlin
weatherData
  .map { it.weatherDesc }
  .filter { it.lowercase().contains("rain") }
  .distinct()
```
```kotlin
weatherData
  .filter { it.weatherDesc.lowercase().contains("rain") }
  .map { it.weatherDesc }
  .distinct()
```
* The **order** of _intermediate operations_ in the pipeline `=>` may **impact the total number of iterations**.
* Custom implementation of an equivalent `eagerMap` and `eagerFilter`.
***
* Kotlin 2 distinct APIs for _collections pipeline_: `Iterable` _versus_ `Sequence`
* `Iterable` and Collections are _eager_ with **horizontal** processing
* `Sequence` should be _lazy_ with **vertical** processing and **can be** infinite.
* **Marble diagrams**:
  * **Time/Data is horizontally** from left to right.
  * **Operations flow vertically**, representing the sequence of operations applied to the data stream

## <a name="aula-28">Lesson 28 - Lazy processing, generators and `yield` operator</a>

* Implementing `lazyMap` and `lazyFilter` equivalent to the **lazy** version of `map` and `filter` for `Sequence`
* Explicit implementation of interface `Iterator`for `lazyMap` and `lazyFilter`.
  * Using auxiliary state for filter: `FilterIteratorState { NotReady, Ready, Finish}`
***
* [Generator](https://en.wikipedia.org/wiki/Generator_(computer_programming)):
  * Like a function, but  **instead** of returning a _single value_,  it produces a _sequence of values_.
  * Uses the `yield` keyword to return the next item in the sequence to the caller.
  * Computation is **suspended** at `yield` and **resumed** when the caller requests the next item (`next()`).
* A generator **can remain suspended indefinitely** without being resumed from its caller.
* [`sequence`](https://kotlinlang.org/docs/sequences.html#from-chunks) - Builds a Sequence lazily _yielding_ values one by one.
* `suspend fun yield(value: T)` - Yields a value to the `Iterator` being built and **suspends** until the next value is requested.
* Example: Implementing alternative `yieldFilter` in 3 lines using the yield.
***
* Homework:
  * Implement `lazyDistinct` and `yieldDistinct` using an explicit Iterator implementation and the Kotlin `yield` feature, respectively.

## <a name="aula-29">Lesson 29 - Exercises with lazy sequences</a>

1. `fun <T> Sequence<T>.concat(other: Sequence<T>) = Sequence<T>`
2. `fun <T : Any?> Sequence<T>.collapse() = Sequence<T>`

## <a name="aula-32">Lesson 32 - Deconstructing yield</a>

* `Continuation<T>`
* `resumeWith(result: Result<Unit>)`
* Suspension points and State Machine
* Custom implementation of `SequenceBuilderIterator`
* Auxiliary interface `Yieldable`

## <a name="aula-33">Lesson 33 - Suspend Functions</a>

* Example cast `fetchSuspend(String)` in `fetchCps(url: String, onComplete: Continuation<String>): Any` 
* Example cast `fetchCps(url: String, onComplete: Continuation<String>): Any` to:
  * `suspend (String) -> String`
* Example state machine in `fetchManyCps`
* Turn lazy in: `fetchManyCpsLazy(...) : Sequence<String>`
* Implement `FetchManyCpsIterator(): Continuation<String>, Iterator<String>`

## <a name="aula-34">Lesson 34 - Lazy Iterator Builder with Suspend Functions</a>

* Implement `FetchManySuspendIterator` field `nextContinuation` to resume `block()`
* Leverage `suspend points` to capture `Continuation` on yield.
* Breakdown `FetchManySuspendIterator` bytecode:
  * `TABLESWITCH`
  * anonymous inner class `FetchManySuspendIterator$block$1`
  * `FetchManySuspendIterator$block$1` field `label`
  * `FetchManySuspendIterator$block$1` fun `invokeSuspend` => `block()`

## <a name="aula-36">Lesson 36 - Garbage Collector</a>

* Local values in Stack `<versus>` Objects in Heap.
* Local variables managed on stack \<_versus_\> Objects managed on Heap by _Garbage Collector_
  * _Stack frame_ on function's execution => cleaned on function completion, including local variables.
  * Unreachable objects are candidates for _Garbage Collector_
* [_Garbage Collection_](https://www.oracle.com/webfolder/technetwork/tutorials/obe/java/gc01/index.html#t2) - "_process of looking at **heap memory**, identifying which objects are **in use** and which are not, and deleting the **unused** objects._"
* Unused object, or _unreferenced_ object.
* In use object, or a _referenced_ object:
  * "_some part of your program still maintains a pointer to that object._"
  * Referenced by a _root_ or belongs to a graph with a _root_ reference.
  * _root reference_: 
    * _Local_ variables - stored in the stack of a thread.
    * _Static_ variables - belong to  the class type stored in _permanent_ generation.
* GC basic process: 1. _Marking_ and 2. _Deletion_.
* _Deletion_ approaches:
  * Normal Deletion => holds a list to free spaces. !! memory allocation slower !!
  *  Deletion with _Compacting_ => move referenced objects together ++ makes new memory allocation faster !!! longer garbage collection time !!!
* _Generational Garbage Collection_:
  * Most objects are short lived => GC is more effective in younger generations.
  * Enhance the performance
* [JVM Generations](https://www.oracle.com/webfolder/technetwork/tutorials/obe/java/gc01/index.html#t3):
  * _Young Generation_ is where all new objects are allocated and aged.
  * _Old Generation_ is used to store long surviving objects.
  * _Permanent generation_ contains metadata, classes and methods.
* "_Stop the World_" events:
  * _minor garbage collection_ - collects the _young generation_.
  * _major garbage collection_ - collects the _old generation_.
* _Young Generation_ process: Eden, Survivor Space 0 and Survivor Space 1.

## <a name="aula-37">Lesson 37 - Closeable</a>

* [The try-with-resources Statement](https://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html)
* A _resource_ is an object that must be _closed_ after use.
* [Kotlin `use{}` extension](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/use.html)
***
* [Finalization](https://www.oracle.com/technical-resources/articles/javase/finalization.html) - used to reclaim **_native resources_** associated with an object.
* Lifetime of a _finalizable_ object: 
  1. created
  2. unreachable 
  3. added to _finalization queue_ 
  4. _finalized_ (_closed_)
  5. GC deleted
* Finalization can delay the GC
* [Avoid Memory-Retention Problems When Subclassing](https://www.oracle.com/technical-resources/articles/javase/finalization.html)

## <a name="aula-38">Lesson 38 - Cleaner</a>

* [`Cleaner`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/ref/Cleaner.html) - manage cleaning actions.
   * `public Cleanable register(Object obj, Runnable action)` - Registers an object and a cleaning action, i.e. `Runnable`
   * `Cleanable` has a single method `clean()` that runs the cleaning action and unregisters the cleanable.
* Explicitly invoke the `clean()` method when the object is closed or no longer needed.
* If the close() method is not called, the cleaning action is called by the Cleaner.