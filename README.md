# Stack & Heap Memory Visualizer

An interactive 3D visualization demonstrating how stack and heap memory work in C/C++ programs, built with Three.js.

**Open `index.html` in a browser to run.**

Controls: `←` `→` Step | `Space` Play/Pause | `R` Reset | Mouse drag to orbit

---

## The Two Memory Regions

Every running program has access to two primary memory regions:

```
┌─────────────────────────────────────────────────────────────┐
│                        MEMORY LAYOUT                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   ┌──────────────┐                    ┌──────────────────┐  │
│   │    STACK     │                    │       HEAP       │  │
│   │              │                    │                  │  │
│   │  ↓ grows down│                    │    grows up ↑    │  │
│   │              │                    │                  │  │
│   │  1-8 MB      │                    │   ~32 GB (RAM)   │  │
│   │  per thread  │                    │     shared       │  │
│   └──────────────┘                    └──────────────────┘  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Stack Memory

### What Lives on the Stack
- **Function parameters** - copies of arguments passed to functions
- **Local variables** - variables declared inside functions
- **Return addresses** - where to resume after a function returns
- **Saved registers** - CPU state preservation

### Stack Characteristics

| Property | Description |
|----------|-------------|
| **Size** | 1-8 MB per thread (configurable) |
| **Allocation** | Automatic - compiler handles it |
| **Deallocation** | Automatic - when function returns |
| **Speed** | Extremely fast (just move stack pointer) |
| **Structure** | LIFO (Last In, First Out) |
| **Thread Safety** | Each thread has its own stack |
| **Fragmentation** | None - always contiguous |

### How the Stack Works

```c
void bar() {
    int z = 30;      // Allocated on bar's frame
}                    // z deallocated automatically

void foo() {
    int y = 20;      // Allocated on foo's frame
    bar();           // Push bar's frame
}                    // y deallocated automatically

int main() {
    int x = 10;      // Allocated on main's frame
    foo();           // Push foo's frame
    return 0;
}                    // x deallocated automatically
```

**Stack during execution:**
```
Step 1:  │ main: x=10 │
Step 2:  │ main: x=10 │ foo: y=20 │
Step 3:  │ main: x=10 │ foo: y=20 │ bar: z=30 │
Step 4:  │ main: x=10 │ foo: y=20 │              ← bar returned
Step 5:  │ main: x=10 │                          ← foo returned
Step 6:  │            │                          ← main returned
```

### Stack Overflow

The stack has a fixed size. If you exceed it:

```c
void infinite_recursion() {
    int big_array[10000];    // 40KB per call
    infinite_recursion();     // Eventually: STACK OVERFLOW!
}
```

**Common causes:**
- Deep/infinite recursion
- Very large local arrays
- Too many nested function calls

---

## Heap Memory

### What Lives on the Heap
- **Dynamically allocated objects** - created with `malloc()`/`new`
- **Data structures** - linked lists, trees, graphs
- **Large buffers** - when too big for stack
- **Data with dynamic lifetime** - outlives function scope

### Heap Characteristics

| Property | Description |
|----------|-------------|
| **Size** | Limited by available RAM (~32 GB typical) |
| **Allocation** | Manual - you call `malloc()` or `new` |
| **Deallocation** | Manual - you must call `free()` or `delete` |
| **Speed** | Slower (find free block, manage metadata) |
| **Structure** | Arbitrary (allocate anywhere) |
| **Thread Safety** | Shared between threads (needs synchronization!) |
| **Fragmentation** | Yes - can fragment over time |

### Heap Allocation in C

```c
// Allocate
int* ptr = malloc(sizeof(int));     // Request 4 bytes
int* arr = malloc(100 * sizeof(int)); // Request 400 bytes

// Use
*ptr = 42;
arr[0] = 1;

// Deallocate (REQUIRED!)
free(ptr);
free(arr);
```

### Heap Allocation in C++

```cpp
// Allocate
int* ptr = new int;           // Single int
int* arr = new int[100];      // Array of 100 ints

// Use
*ptr = 42;
arr[0] = 1;

// Deallocate (REQUIRED!)
delete ptr;
delete[] arr;  // Note: delete[] for arrays!
```

---

## The Stack-Heap Relationship

### Pointers: The Bridge Between Stack and Heap

```c
int main() {
    // 'ptr' lives on STACK (8 bytes for the pointer itself)
    // The memory it points to lives on HEAP (4 bytes for the int)
    int* ptr = malloc(sizeof(int));

    //  STACK                    HEAP
    //  ┌─────────┐             ┌─────────┐
    //  │ ptr: ────────────────→│ (value) │
    //  │ 0x7fff  │             │ 0x1000  │
    //  └─────────┘             └─────────┘

    *ptr = 42;  // Write to heap via pointer

    int x = *ptr;  // Read from heap via pointer

    free(ptr);  // Deallocate heap memory
}
```

### Common Pattern: Stack Pointer to Heap Data

```c
typedef struct {
    char name[100];
    int age;
} Person;

void process_person() {
    // Pointer on stack, struct on heap
    Person* p = malloc(sizeof(Person));

    strcpy(p->name, "Alice");
    p->age = 30;

    // ... use p ...

    free(p);  // Don't forget!
}
```

---

## Function Calls In Detail

### What Happens When You Call a Function

```c
int add(int a, int b) {
    int sum = a + b;
    return sum;
}

int main() {
    int result = add(5, 3);
    return 0;
}
```

**Step-by-step breakdown:**

1. **Before call:** main's frame exists with space for `result`
2. **Push arguments:** Values 5 and 3 are copied (pass by value!)
3. **Push return address:** Where to resume in main
4. **Create new frame:** Space for `a`, `b`, `sum`
5. **Execute function:** Compute sum = 8
6. **Return value:** Place 8 in designated location
7. **Pop frame:** Remove add's frame
8. **Resume:** Continue in main, result = 8

### Pass by Value vs Pass by Pointer

```c
// PASS BY VALUE - receives a COPY
void increment_value(int x) {
    x++;  // Only modifies the copy!
}

// PASS BY POINTER - receives address
void increment_pointer(int* x) {
    (*x)++;  // Modifies the original!
}

int main() {
    int num = 5;

    increment_value(num);
    printf("%d\n", num);  // Still 5!

    increment_pointer(&num);
    printf("%d\n", num);  // Now 6!
}
```

---

## Recursion and the Stack

### How Recursion Uses the Stack

```c
int factorial(int n) {
    if (n <= 1) return 1;          // Base case
    return n * factorial(n - 1);   // Recursive case
}

int main() {
    int result = factorial(3);
    return 0;
}
```

**Stack during factorial(3):**

```
Call factorial(3):
│ main          │ factorial(3)  │
                 n=3, waiting...

Call factorial(2):
│ main          │ factorial(3)  │ factorial(2)  │
                 n=3, waiting... n=2, waiting...

Call factorial(1):
│ main          │ factorial(3)  │ factorial(2)  │ factorial(1)  │
                 n=3, waiting... n=2, waiting... n=1, BASE CASE!

Return 1:
│ main          │ factorial(3)  │ factorial(2)  │
                 n=3, waiting... n=2, receives 1, computes 2*1=2

Return 2:
│ main          │ factorial(3)  │
                 n=3, receives 2, computes 3*2=6

Return 6:
│ main          │
 result = 6
```

### Key Insight
Each recursive call gets its **own stack frame** with its **own copy of local variables**. This is why recursion works - the stack preserves each call's state.

---

## Memory Bugs

### 1. Memory Leak (Heap)

```c
void leak() {
    int* ptr = malloc(sizeof(int));
    // Forgot to free(ptr)!
}  // ptr goes out of scope, memory is orphaned

// Called 1000 times = 4000 bytes leaked
```

**Symptoms:** Program memory usage grows over time

### 2. Dangling Pointer (Heap)

```c
int* get_pointer() {
    int* ptr = malloc(sizeof(int));
    *ptr = 42;
    free(ptr);    // Memory freed
    return ptr;   // Returning freed pointer!
}

int main() {
    int* p = get_pointer();
    printf("%d\n", *p);  // UNDEFINED BEHAVIOR!
}
```

**Symptoms:** Random crashes, corrupted data

### 3. Use After Free (Heap)

```c
int* ptr = malloc(sizeof(int));
*ptr = 42;
free(ptr);
*ptr = 100;  // Writing to freed memory!
```

**Symptoms:** Corruption, security vulnerabilities

### 4. Stack Use After Return

```c
int* bad_function() {
    int local = 42;
    return &local;  // Returning address of local variable!
}  // local is deallocated here

int main() {
    int* ptr = bad_function();
    printf("%d\n", *ptr);  // UNDEFINED BEHAVIOR!
}
```

**Symptoms:** Garbage values, crashes

### 5. Double Free (Heap)

```c
int* ptr = malloc(sizeof(int));
free(ptr);
free(ptr);  // Freeing again!
```

**Symptoms:** Crash, heap corruption

---

## Stack vs Heap: When to Use Which

### Use STACK When:
- Size is known at compile time
- Data is small (< few KB)
- Data lifetime matches function scope
- You want automatic cleanup
- Performance is critical

### Use HEAP When:
- Size is determined at runtime
- Data is large
- Data must outlive function scope
- You need to share data between functions
- You're building dynamic data structures

### Example: Choosing the Right Memory

```c
void example() {
    // STACK - small, known size, local scope
    int counter = 0;
    char buffer[256];

    // HEAP - unknown size at compile time
    size_t n = get_user_input();
    int* dynamic_array = malloc(n * sizeof(int));

    // HEAP - must outlive this function
    Node* node = malloc(sizeof(Node));
    add_to_global_list(node);

    // Clean up what we own
    free(dynamic_array);
    // Don't free node - it's now owned by the list
}
```

---

## Thread Considerations

### Stack: Thread-Safe by Default
Each thread has its own stack. Local variables are automatically thread-safe.

```c
void* thread_function(void* arg) {
    int local = 0;  // Each thread has its own 'local'
    local++;        // No race condition
    return NULL;
}
```

### Heap: Shared, Needs Synchronization
All threads share the heap. Concurrent access needs protection.

```c
int* shared_data;  // Global pointer to heap

void* thread_function(void* arg) {
    // DANGER: Race condition!
    *shared_data += 1;

    // SAFE: Use mutex
    pthread_mutex_lock(&mutex);
    *shared_data += 1;
    pthread_mutex_unlock(&mutex);

    return NULL;
}
```

---

## Quick Reference

| Aspect | Stack | Heap |
|--------|-------|------|
| **Size** | 1-8 MB | ~32 GB |
| **Speed** | Very fast | Slower |
| **Allocation** | Automatic | Manual (`malloc`/`free`) |
| **Lifetime** | Function scope | Until `free()` called |
| **Thread safety** | Thread-local | Shared (needs sync) |
| **Fragmentation** | None | Yes |
| **Overflow** | Stack overflow | Out of memory |
| **Access** | Direct | Via pointers |
| **Layout** | Contiguous, LIFO | Scattered |

---

## The Visualization

This visualizer demonstrates:

1. **Stack frames** (cyan disks) - pushing when functions are called, popping when they return
2. **Heap allocations** (green sphere) - created by `malloc()`, persists until `free()`
3. **Pointer relationships** (orange arrow) - connecting stack variables to heap memory
4. **Data flow direction** - particles show whether we're reading from or writing to heap
5. **Code execution** - highlighted line shows what's about to execute
6. **State explanations** - detailed breakdown of what's happening at each step

The example code traces through:
- Entering `main()` and allocating stack space
- Calling `malloc()` to create heap memory
- Recursive `factorial()` calls growing the stack
- Stack unwinding as functions return
- Writing to heap via pointer dereference
- Reading from heap to return final value
- Memory leak demonstration (heap persists after program ends)

---

## Further Reading

- [Memory Layout of C Programs](https://www.geeksforgeeks.org/memory-layout-of-c-program/)
- [Stack vs Heap Memory](https://www.programmerinterview.com/data-structures/difference-between-stack-and-heap/)
- [Valgrind Memory Debugger](https://valgrind.org/)
- [AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html)
