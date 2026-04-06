# Python Generators in Current CPython

This is a ground-up explanation of how generators work in **current CPython**.
It is accurate for the modern interpreter architecture used in the Python 3.11+ era, where generators are built around an embedded interpreter frame rather than being modeled primarily as a heap-owned `PyFrameObject`.

---

## Executive summary

A generator in current CPython is best understood as:

- a **generator object** (`PyGenObject`),
- containing an **embedded interpreter frame** (`_PyInterpreterFrame`),
- plus some **execution-state metadata**,
- which can be **resumed** and **suspended** without keeping its state on the C stack.

The most important modern implementation detail is this:

> The generator's real execution state lives in an embedded `_PyInterpreterFrame` inside the generator object, not primarily in a `PyFrameObject`.

A Python-level frame object may still exist, but it is usually **materialized lazily** only when needed for introspection, tracing, debugging, or APIs like `g.gi_frame`.

---

## 1. Core implementation: the modern generator object

At the C level, CPython generators are represented by `PyGenObject`.

Conceptually, the object looks like this:

```c
// Simplified, conceptual sketch — not verbatim source
typedef struct {
    PyObject_HEAD

    /* Embedded execution frame */
    _PyInterpreterFrame gi_iframe;

    /* Execution state */
    int8_t gi_frame_state;   // FRAME_CREATED, FRAME_SUSPENDED, FRAME_EXECUTING, FRAME_COMPLETED, FRAME_CLEARED

    /* Exception state used when resuming */
    _PyErr_StackItem gi_exc_state;

    /* Current delegated subiterator (for yield from), or NULL */
    PyObject *gi_yieldfrom;

    /* Metadata */
    PyObject *gi_name;
    PyObject *gi_qualname;

    /* Other runtime fields may exist depending on generator/coroutine flavor */
} PyGenObject;
```

Important points:

- The **real execution frame** is `gi_iframe`, an embedded `_PyInterpreterFrame`.
- The generator's state is tracked by **`gi_frame_state`**, not separate `gi_running` and `gi_suspended` booleans.
- The Python-visible `gi_frame` attribute is derived from, or backed by, a lazily-created `PyFrameObject` when needed.
- `gi_yieldfrom` holds the active subiterator during a `yield from`, or `NULL` when not delegating. The field is real and Python-accessible, but the delegation mechanics are driven by interpreter bytecode (`SEND`), not the field alone.

---

## 2. Memory model: where state actually lives

When a generator is suspended, its state does **not** live on the C stack.

Instead, the suspended state is preserved in heap-allocated objects, primarily:

- the `PyGenObject` itself,
- its embedded `_PyInterpreterFrame`,
- any heap objects referenced by locals or the evaluation stack.

### Object relationship

```mermaid
flowchart TD
    G[PyGenObject<br/>generator instance]
    I[_PyInterpreterFrame<br/>embedded in generator]
    C[PyCodeObject<br/>bytecode + metadata]
    F[PyFrameObject<br/>optional, materialized lazily]
    H[Heap objects referenced by locals<br/>lists dicts user objects closures]

    G --> I
    I --> C
    I --> H
    I -. may expose as .-> F
```

### What is stored in the embedded interpreter frame

The embedded `_PyInterpreterFrame` holds the generator's live execution state, including:

- the code object,
- local variables,
- cell/free variables,
- the evaluation stack,
- the current instruction pointer,
- links needed when the generator is actively executing.

In modern CPython, the saved instruction position is tracked using the interpreter frame's **instruction pointer** rather than the older mental model of relying mainly on `f_lasti` inside a `PyFrameObject`.

---

## 3. Stack vs heap: the important distinction

| Aspect | Normal function call | Generator |
|---|---|---|
| Execution state while running | Active C/interpreter call chain | Active C/interpreter call chain |
| State after suspension | Gone | Preserved |
| Persistent frame storage | Usually not needed after return | Stored in embedded `_PyInterpreterFrame` |
| Python-visible frame object | Created as needed | Created lazily as needed |
| Instruction position | Current interpreter state | Saved in embedded frame |
| Locals after pause | Not applicable | Remain alive |

The key idea is:

- **While executing**, a generator participates in the normal interpreter call flow.
- **When suspended**, its live state remains preserved in heap-backed structures owned by the generator object.

So the modern statement is not:

> “Generators keep a `PyFrameObject` on the heap.”

It is more accurate to say:

> “Generators keep an embedded `_PyInterpreterFrame` alive inside the generator object, and may create a `PyFrameObject` wrapper when Python-level frame access is needed.”

---

## 4. What happens when you create a generator

Given:

```python
def gen():
    x = 1
    yield x
    x = 2
    yield x

g = gen()
```

Calling `gen()` does **not** immediately run the body.

In current CPython, generator functions begin with machinery equivalent to a `RETURN_GENERATOR` step.
That step:

1. creates a new `PyGenObject`,
2. allocates/initializes its embedded `gi_iframe`,
3. moves the call frame state into the embedded frame (the original caller frame is not preserved separately),
4. marks the frame as generator-owned,
5. returns the generator object immediately.

### Creation flow

```mermaid
sequenceDiagram
    participant Caller
    participant Func as generator function call
    participant Gen as PyGenObject
    participant Frame as embedded _PyInterpreterFrame

    Caller->>Func: gen()
    Func->>Gen: create generator object
    Gen->>Frame: initialize embedded interpreter frame
    Func-->>Caller: return generator object
    Note over Caller,Gen: No user bytecode in the body has executed yet
```

At this point:

- the generator is in a **created** state,
- locals exist only as initialized frame slots,
- execution has not yet advanced to the first user instruction past startup.

---

## 5. What happens on `next(g)` or `g.send(None)`

The first `next(g)` or `g.send(None)` resumes the saved embedded frame.

Conceptually:

1. CPython checks the generator state.
2. If it is already executing, CPython raises `ValueError`.
3. CPython marks it as executing.
4. CPython resumes evaluation of `gi_iframe`.
5. Execution continues until the next `yield`, `return`, or exception.
6. On `yield`, CPython marks the frame suspended and returns the yielded value.
7. On `return`, CPython finishes the generator and raises `StopIteration` to the caller.

A modern conceptual sketch looks like this:

```c
// Conceptual pseudocode, not verbatim source
PyObject *gen_next(PyGenObject *gen) {
    if (gen is already executing) {
        raise ValueError("generator already executing");
    }

    mark gen as EXECUTING;
    PyObject *result = resume_embedded_interpreter_frame(&gen->gi_iframe);

    if (frame yielded) {
        mark gen as SUSPENDED;
        return result;
    }

    if (frame returned) {
        mark gen as FINISHED;
        raise StopIteration(result_if_any);
    }

    if (frame raised exception) {
        propagate exception;
    }
}
```

The important correction to older explanations is that modern CPython does **not** center this process around calling `PyEval_EvalFrameEx(PyFrameObject*, ...)` on a stored `PyFrameObject`.
It resumes the generator's embedded interpreter frame.

---

## 6. What `yield` does in modern CPython

When execution reaches a `yield`, CPython:

- produces the yielded value,
- saves the current execution position in the embedded interpreter frame,
- stores generator-related exception state,
- changes the generator state to a suspended state,
- returns control to the caller.

### Suspension lifecycle

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Executing: next() / send(None)
    Executing --> Suspended: yield
    Suspended --> Executing: next() / send(value) / throw(...)
    Executing --> Finished: return / fall off end
    Finished --> Cleared: cleanup / deallocation
```

The value yielded is returned to the caller immediately, but the frame stays alive.
That is why all locals remain available when the generator is resumed.

---

## 7. Where the instruction pointer lives now

Older explanations often say:

> “`f_lasti` is the frozen program counter.”

That is no longer the right primary model for modern CPython.

For current CPython, the better model is:

- the generator's suspended execution position is tracked in the embedded interpreter frame,
- the active bytecode location is represented by the frame's instruction pointer, stored in the `prev_instr` field of `_PyInterpreterFrame`,
- a `PyFrameObject` may reflect this state when materialized, but it is not the primary execution storage.

So if you are explaining *current* CPython internals, use:

- **embedded interpreter frame**
- **saved instruction pointer**

not:

- **heap `PyFrameObject` + `f_lasti` as the core mechanism**

---

## 8. What happens to locals and referenced objects

Suspension keeps all live references reachable from the frame alive.
That includes:

- local variables,
- closure cells,
- temporary values still on the evaluation stack,
- the current delegated iterator in a `yield from` chain,
- exception state relevant to resumption.

Example:

```python
def gen():
    big = [0] * 1_000_000
    yield 1
    yield 2
```

After the first `yield`, `big` is still strongly referenced by the generator's preserved frame state.
The list is not freed until the generator:

- resumes and eventually drops the reference,
- is explicitly closed,
- is garbage-collected,
- or has its frame cleared during final cleanup.

So generators are **lazy**, but not automatically **tiny**.

A more accurate statement than “generators use constant memory” is:

> Generators avoid materializing the whole output sequence, but they retain whatever live state their suspended frame still references.

---

## 9. Python-visible frames: `g.gi_frame`

Current CPython still exposes a generator frame at Python level via `g.gi_frame`, but that does **not** mean the generator fundamentally executes out of a `PyFrameObject`.

Instead:

- the authoritative execution state is the embedded `_PyInterpreterFrame`,
- a `PyFrameObject` may be created lazily to expose that state to Python code,
- once created, a `PyFrameObject` may outlive the generator if external code holds a reference to it; frame slots kept alive this way will not be cleared until the frame object itself is collected,
- if such a frame object survives independently, CPython may transfer ownership or preserve frame data appropriately during cleanup.

This distinction matters for understanding modern performance and memory behavior.

---

## 10. `yield from` in current CPython

`gi_yieldfrom` is a real field on `PyGenObject` and is Python-accessible — it holds the active subiterator while a `yield from` is in progress, or `None`/`NULL` when not delegating.

The misconception to avoid is treating this field as the primary *mechanism* of delegation. The actual work is done by interpreter bytecode: in current CPython, `yield from` is implemented by interpreter machinery centered on the **`SEND`** / **`YIELD_VALUE`** execution loop and the preserved generator frame state.

Semantically, `yield from subiter` does this:

- values produced by the subiterator go directly to the outer caller,
- values sent into the delegating generator are forwarded to the subiterator,
- exceptions thrown into the delegating generator are forwarded when appropriate,
- `StopIteration.value` from the subiterator becomes the value of the `yield from` expression.

### Delegation flow

```mermaid
flowchart LR
    Caller --> Parent[delegating generator]
    Parent --> Child[subiterator or subgenerator]
    Child --> Parent
    Parent --> Caller

    Caller -. send/throw/close .-> Parent
    Parent -. forwards protocol operations .-> Child
```

### Conceptual protocol

This is still well described by the PEP 380 semantics:

- `next()`/`send(None)` advance the subiterator,
- `send(x)` forwards `x`,
- `throw(e)` forwards exceptions when supported,
- `close()` tries to close the active subiterator,
- when the subiterator finishes, its `StopIteration.value` becomes the result of `yield from`.

So the modern correction is:

> `yield from` is primarily a protocol-level delegation implemented by the interpreter and generator frame machinery, not best explained as a single dedicated long-lived pointer field in the core object layout.

---

## 11. Re-entrancy and “generator already executing”

This behavior is still real and important.

If a generator is resumed while it is already active, CPython raises:

```python
ValueError: generator already executing
```

In current CPython (3.12+) this check is derived from the generator's **frame state**, not from a standalone `gi_running` flag. `gi_running` existed as a real field for a long time and persisted through the 3.11 era; the transition to frame-state-based tracking was part of the interpreter refactor in that period.

---

## 12. Exhaustion and cleanup

When a generator:

- executes `return`,
- falls off the end of the function,
- or terminates with an unhandled exception,

its frame transitions to a finished state.

After that:

- further `next()` calls raise `StopIteration`,
- references held by frame slots become eligible for clearing during cleanup,
- the embedded frame may be cleared,
- any materialized Python frame object may require special handling if it still exists independently.

### Cleanup overview

```mermaid
flowchart TD
    A[Generator finishes] --> B[Frame state becomes finished]
    B --> C[Further iteration raises StopIteration]
    C --> D[Frame references can be cleared]
    D --> E[Generator deallocation or frame clearing]
```

For explicit shutdown, `g.close()` throws `GeneratorExit` into the suspended generator.
If the generator exits normally, cleanup proceeds.
If it yields a value instead of terminating, CPython raises `RuntimeError`.

---

## 13. A modern, accurate mental model

If you want a compact explanation that matches current CPython, use this:

> A generator is a resumable Python execution context stored in a `PyGenObject` that embeds its own `_PyInterpreterFrame`. On `yield`, CPython suspends that embedded frame, preserving locals, stack values, and instruction position on the heap. On `next()` or `send()`, CPython resumes that embedded frame. A Python-level `PyFrameObject` may be created lazily for introspection, but it is not the primary execution storage.

---

## 14. What to avoid saying today

These statements are outdated or misleading for modern CPython:

- “A generator is basically a `PyFrameObject *gi_frame` plus flags.”
- “The core saved program counter is `f_lasti`.”
- “`next(g)` resumes by calling `PyEval_EvalFrameEx` on `gi_frame`.”
- "`yield from` is purely the `gi_yieldfrom` pointer; the field itself is the mechanism." (`gi_yieldfrom` is a real field, but delegation is driven by the `SEND` bytecode — the field tracks state, it doesn't implement the protocol.)
- “Generators always use constant memory.”

Better replacements:

- “Generators embed an `_PyInterpreterFrame`.”
- “Suspension state is tracked by generator frame state plus saved interpreter-frame position.”
- “Python frame objects are exposed lazily when needed.”
- “`yield from` is implemented as delegated iterator protocol handling in the interpreter.”
- “Generators are lazy, but retain all live referenced state.”

---

## 15. Final summary

Current CPython generators work by storing a resumable **embedded interpreter frame** inside the generator object itself.
When a generator yields, CPython preserves:

- local variables,
- the evaluation stack,
- exception state,
- and the current instruction position,

all without keeping that state on the C stack.

When resumed, CPython continues executing the embedded frame until the next `yield`, `return`, or exception.
A Python-visible frame object may exist, but it is a secondary, introspection-oriented wrapper around the real execution state.

That is the modern implementation model.
