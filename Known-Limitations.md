This is a list of known limitations of the current plugin. They may be addressed in future versions:

 - specialized fields in the constructor
```scala
     class C[@minispec T](t: T)     // use (val t: T) instead
```
 - curried parameters: 
```scala
     def foo(x: X)(y: Y)(z: Z)      // use (x: X, y: Y: z: Z) instead
     class C(x: X)(y: Y)(z: Z)      // same
```
 - implicit parameters:
```scala
     class C[@minispec T: Manifest] // use class C[@minispec T](mf: Manifest[T])
                                    // and explicitly pass the manifest where needed
```
 - inheritance does not work yet
```scala
     class C[@minispec T]
     class D[@minispec T] extends [C] 
     // currently, there is no way around this limitation
```
 - instantiating types with refinements
```scala
     class C[@minispec T]
     new C { def foo = 1 } // not supported
```
 - private values are not supported:
```scala
     class C[@minispec T] {
       private val t: T = ???       // use val t: T = ??? instead
     }
```