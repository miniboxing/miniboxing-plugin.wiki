# Motivation

* Losing type information
* Conservative transformation is cumbersome, we want to leave adaptation at the end
* Motivating examples:
  * useless representation conversions:
    ```scala
    def foo(t: T) = {
      ...
      t
      // translated to:
      // minibox2box(t)
      ...
    }
    ```
    and
    ```scala
    val a: T = ...
    val b: T = ...
    val c: T = if (cond) a else b
    // translated to:
    // val c: Long = box2minibox(if (cond) minibox2box(a) else minibox2box(b))
    ```
  * xyz

---

**Q: Why do we need an intermediary transformation?**

A: Because once you transformed something from `T` to `Long` you lost the information that the `Long` corresponds to `T`.

---

**Q: When is the best time to add the explicit transformations?**

A: I don't know.

Introducing them early:

 * (+) provably will not prevent future transformations **TODO: Prove**
 * (+) since new transformations can mess up types, it's good to introduce the transformations explicitly
 * (+) can hijack the expected type to propagate miniboxing information
 * (-) need to be carried around

Introducing them late:

 * (+) no need to carry them around
 * (+) could retype everything -- thus would get all types right 
 * (-) at the cost of retyping
 * (-) since annotated types may have incorrectly been added, may not be correct