# SnekObject: A Dynamic Object System with Reference Counting in C

This project is a hands-on implementation of a dynamic object system in C, featuring automatic memory management using a reference counting garbage collector (GC). It demonstrates how to create and manage objects of different types (integers, floats, strings, and even complex container types like vectors and arrays) without the usual complexities of manual `malloc` and `free`.

## Learning Source

The concepts and implementation details for this project were learned from the "Learn Memory Management in C" course on Boot.dev.

-   **Course Link**: [https://www.boot.dev/courses/learn-memory-management-c](https://www.boot.dev/courses/learn-memory-management-c)

## Features

-   **Dynamic Typing**: A single `snek_object_t` type can represent various data kinds.
-   **Multiple Data Types Supported**:
    -   `INTEGER`
    -   `FLOAT`
    -   `STRING`
    -   `VECTOR3` (a container for three other `snek_object_t` instances)
    -   `ARRAY` (a container for a dynamic list of other `snek_object_t` instances)
-   **Automatic Memory Management**: Implements a reference counting garbage collector to automatically deallocate objects when they are no longer in use.

## How to Build and Run

As there is no `Makefile`, you can compile the project using a standard C compiler like `gcc`:

```sh
gcc -o snek main.c snekobject.c -std=c99
```

Then, run the compiled executable:

```sh
./snek
```

## Core Concept: How Reference Counting Works

Manual memory management in C is powerful but notoriously error-prone. Forgetting to `free` memory leads to leaks, while freeing memory more than once (a "double free") or using it after it has been freed ("use-after-free") can lead to crashes and security vulnerabilities.

This project avoids these issues by using **Reference Counting**.

### The Big Idea

The core principle is simple: **we keep a count of how many things are currently using an object.**

Every `snek_object_t` has an integer field called `refcount`. This counter tracks the number of references (from variables, other objects, etc.) that point to it.

1.  **Creation**: When a new object is created using one of the `new_snek_*` functions, it starts its life with a `refcount` of **1**. This single reference is held by the variable that the new object is assigned to.

    ```c snekobject.c#L8-14
    snek_object_t *_new_snek_object() {
      snek_object_t *obj = calloc(1, sizeof(snek_object_t));
      if (obj == NULL) {
        return NULL;
      }

      obj->refcount = 1;
      return obj;
    }
    ```

2.  **Adding a Reference**: Whenever a new reference to an object is created, its `refcount` is incremented. This happens when an object is stored inside a container, like a `VECTOR3` or an `ARRAY`. The container now "owns" a reference to the object. We use `refcount_inc()` for this.

    ```c snekobject.c#L198-201
    // When an item is placed in an array...
    bool snek_array_set(...) {
      // ... we increment its reference count.
      refcount_inc(value);
      // ...
    }
    ```

3.  **Removing a Reference**: When a reference to an object is no longer needed, its `refcount` is decremented. This is the most critical part. In our `main.c`, instead of calling `free`, we call `refcount_dec()` when a variable is about to go out of scope.

    ```c main.c#L87-90
    // The `main` function is done with these objects.
    // It releases its ownership by decrementing the count.
    refcount_dec(int_object);
    refcount_dec(float_object);
    ```

### The Magic: Automatic Deallocation

The `refcount_dec` function contains the logic that makes the garbage collector work. After decrementing the count, it immediately checks if the count has reached zero.

```c snekobject.c#L26-32
void refcount_dec(snek_object_t *obj) {
  // ...
  obj->refcount--;

  if (obj->refcount == 0) {
    refcount_free(obj);
  }
}
```

If the `refcount` is zero, it means that *no one* is using the object anymore, and it is safe to deallocate its memory. The `refcount_free` function is then called.

### Recursive Freeing

What happens when we free a container object like an `ARRAY`? Simply freeing the memory for the array object isn't enough; the objects *inside* the array might now also be ready for collection.

The `refcount_free` function handles this by being recursive. Before it frees the container itself, it first calls `refcount_dec` on all the objects it contains.

```c snekobject.c#L60-65
  case ARRAY:
    for (int i = 0; i < obj->data.v_array.size; i++) {
      // Decrement the count of each element in the array
      refcount_dec(obj->data.v_array.elements[i]);
    }
    // Free the array's internal element list
    free(obj->data.v_array.elements);
    // Free the array object itself
    free(obj);
    return;
```

This can trigger a cascade of deallocations. If freeing an array causes an object inside it to reach a `refcount` of zero, that object will also be freed, which might in turn trigger more deallocations if it's also a container.

## A Critical Limitation: Circular References

Simple reference counting has one major weakness: **circular references** (or reference cycles).

This occurs when two or more objects hold references to each other. Consider this example from `main.c`:

```c main.c#L192-195
  snek_object_t *first_obj = new_snek_array(1);
  snek_object_t *second_obj = new_snek_array(1);
  snek_array_set(first_obj, 0, second_obj);
  snek_array_set(second_obj, 0, first_obj);
```

Here:
1.  `first_obj` is created with `refcount = 1`.
2.  `second_obj` is created with `refcount = 1`.
3.  `second_obj` is put inside `first_obj`, so `second_obj->refcount` becomes **2**.
4.  `first_obj` is put inside `second_obj`, so `first_obj->refcount` becomes **2**.

Now, when we are done with the main variables, we call `refcount_dec` on both:

```c main.c#L198-199
  refcount_dec(first_obj);  // refcount becomes 1
  refcount_dec(second_obj); // refcount becomes 1
```

The reference counts never reach zero! `first_obj` is kept alive by `second_obj`, and `second_obj` is kept alive by `first_obj`. Even though there are no external variables pointing to them, they will never be deallocated.

**This is a memory leak.** It is the fundamental trade-off for the simplicity of this garbage collection technique. More advanced garbage collectors (like those in Python or Java) use more complex algorithms (like cycle detection) to solve this problem.

### Why Not Manually Decrement Again to Break the Cycle?

A common thought is: "If the reference counts are stuck at 1, why not just call `refcount_dec` on them a second time?"

While this seems logical, it fails for two important reasons:

1.  **It Causes a "Use-After-Free" Crash**: The first extra call to `refcount_dec(first_obj)` would successfully trigger a chain reaction that frees *both* objects. The problem is the second call, `refcount_dec(second_obj)`. By the time this line is reached, the memory for `second_obj` has already been deallocated. Attempting to access it will cause a "use-after-free" error, which leads to undefined behavior and will almost certainly crash the program.

2.  **It Defeats the Purpose of Automatic GC**: The goal of a garbage collector is to relieve the programmer from tracking object lifetimes. If you have to manually identify every cycle and then write special code to "double-decrement" the counts, you have lost the benefit of automatic memory management. This manual intervention is more complex and error-prone than simply using `free`. The limitation is inherent to the simple GC algorithm itself.