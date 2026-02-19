---
theme: default
title: Stepanov's Advice
fonts:
  sans: Noto Sans
  serif: Noto Serif
  mono: Fantasque Sans Mono
contextMenu: false
---

<style>
  :root {
    --slidev-code-font-size: 14px;
    --slidev-code-line-height: 20px;
  }
</style>

# Concepts

---
layout: two-cols
---

# Requirements

- Syntax
- Semantics
- Complexity

::right::

```cpp
void copy(int* it, int* end, int* out)
{
    while (it != end) {
        *out = *it;
        ++it;
        ++out;
    }
}
```

---
layout: two-cols
---

# Syntactic Requirements

The code compiles.

- `it != end` can be evaluated as `bool`.
- `*out` evaluates to an LValue.
- `*it` evaluates to an RValue.
- `++it` and `++out` are valid expressions.

::right::

```cpp
void copy(int* it, int* end, int* out)
{
    while (it != end) {
        *out = *it;
        ++it;
        ++out;
    }
}
```

---
layout: two-cols
---

# Semantic Requirements

The expressions have a well defined meaning:

- `it != end` evaluates to `false` at the end.
- `*out = *it` copies an element.
- `++it` and `++out` perform an increment.

::right::

```cpp
void copy(int* it, int* end, int* out)
{
    while (it != end) {
        *out = *it;
        ++it;
        ++out;
    }
}
```

---
layout: two-cols
---

# Complexity Requirements

$O(n)$ as long as those are $O(1)$:

- `it != end`
- `*out = *it`
- `++it` and `++out`

::right::

```cpp
void copy(int* it, int* end, int* out)
{
    while (it != end) {
        *out = *it;
        ++it;
        ++out;
    }
}
```

---
layout: two-cols
---

<v-switch at=1>
  <template #0>
    <h1>Replacing types</h1>
    <p>The program remains correct,<br>
       as long as the types have the same properties.</p>
  </template>
  <template #1>
    <h1>Replacing types</h1>
    <p>The program remains correct,<br>
       as long as the types have the same properties.</p>
  </template>
  <template #2>
    <h1>Increased Utility</h1>
    <p>Designed in terms of <i>type requirements</i><br>
       rather than <i>concrete types</i>.</p>
  </template>
</v-switch>

::right::

````md magic-move
```cpp
void copy(int* it, int* end, int* out)
{
    while (it != end) {
        *out = *it;
        ++it;
        ++out;
    }
}
```

```cpp
void copy(float* it, float* end, double* out)
{
    while (it != end) {
        *out = *it;
        ++it;
        ++out;
    }
}
```

```cpp
template <typename I, typename O>
    requires(InputIterator(I) && OutputIterator(O))
void copy(I it, I end, O out)
{
    while (it != end) {
        *out = *it;
        ++it;
        ++out;
    }
}
```
````

---
layout: two-cols
---

# Increased Utility

Designed in terms of *type requirements*\
rather than *concrete types*.

::right::

````md magic-move
```cpp
memcpy(dst, src, 4);
```

```cpp
copy(src, src + 4, dst);
```

```cpp
auto v = std::vector<int>{};
copy(std::istream_iterator<int>(std::cin),
     std::istream_iterator<int>(),
     std::back_inserter(v));
```
````

---
layout: quote
---

# *Types* represent *species*,
# *concepts* represent *genera*.

---

# Concept Terminology

- Concept C ***is modeled by*** type T or type T ***models*** concept C.

- Concept C' ***refines*** concept C and concept C ***weakens*** concept C'.
