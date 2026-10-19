# C++ Stack (`std::stack`) — Complete DSA Reference

> A practical reference for stack creation, STL operations, stack of pairs, traversal, complexity, common mistakes, and interview patterns.

## Table of Contents

1. [What is a stack?](#1-what-is-a-stack)
2. [Header and declarations](#2-header-and-declarations)
3. [Core operations](#3-core-operations)
4. [Complete runnable example](#4-complete-runnable-example)
5. [Stack of pairs and other types](#5-stack-of-pairs-and-other-types)
6. [Traversal, copying, and clearing](#6-traversal-copying-and-clearing)
7. [What `std::stack` supports and does not support](#7-what-stdstack-supports-and-does-not-support)
8. [Underlying containers](#8-underlying-containers)
9. [Important DSA patterns](#9-important-dsa-patterns)
10. [Monotonic stack templates](#10-monotonic-stack-templates)
11. [Complexity reference](#11-complexity-reference)
12. [Common mistakes](#12-common-mistakes)
13. [Practice checklist](#13-practice-checklist)
14. [Minimal template](#14-minimal-template)

---

## 1. What is a stack?

A **stack** is a linear data structure that follows **LIFO (Last In, First Out)**. The last element inserted is the first one removed.

After these operations:

```cpp
stack<int> st;
st.push(10);
st.push(20);
st.push(30);
```

The stack looks like this:

```text
TOP -> 30
       20
       10 <- BOTTOM
```

Calling `st.pop()` removes `30`.

In C++, `std::stack` is a **container adaptor**. It exposes a stack interface over another container. It does not provide direct indexing or iterators.

## 2. Header and declarations

### Header

```cpp
#include <stack>
#include <iostream>
using namespace std;
```

For competitive programming, this is also common:

```cpp
#include <bits/stdc++.h>
using namespace std;
```

`bits/stdc++.h` is a GCC convenience header, not part of standard C++. Specific headers are more portable.

### Common declarations

```cpp
stack<int> st;       // integers
stack<char> chars;   // characters
stack<string> words; // strings
stack<double> vals;  // floating-point values
stack<bool> flags;   // booleans
```

Use distinct variable names for multiple stacks in the same scope.

## 3. Core operations

Assume `stack<int> st;`.

| Operation | Example | Meaning | Typical complexity |
|---|---|---|---|
| `push(x)` | `st.push(10);` | Insert a copy of `x` at the top | O(1) |
| `emplace(args...)` | `st.emplace(10);` | Construct an element at the top | O(1) |
| `top()` | `st.top()` | Access the top element by reference | O(1) |
| `pop()` | `st.pop();` | Remove the top element; returns `void` | O(1) |
| `empty()` | `st.empty()` | Returns `true` if empty | O(1) |
| `size()` | `st.size()` | Number of elements | O(1) |
| `swap(other)` | `st.swap(other);` | Exchange contents with another compatible stack | Constant-time in typical standard-container cases |

### `push()`

```cpp
st.push(10);
st.push(20); // 20 is now on top
```

### `emplace()`

```cpp
stack<pair<int, int>> st;
st.emplace(5, 2); // constructs pair<int, int>{5, 2} at the top
```

For a pair, `st.push({5, 2})` is also valid.

### `top()`

```cpp
if (!st.empty()) {
    cout << st.top() << '\n';
}
```

`top()` returns a reference to the top element. Calling it when the stack is empty is invalid.

### `pop()`

```cpp
if (!st.empty()) {
    int x = st.top(); // save the value first
    st.pop();         // then remove it
    cout << x << '\n';
}
```

**Important:** `pop()` does not return the removed value.

### `empty()` and `size()`

```cpp
if (st.empty()) {
    cout << "Stack is empty\n";
}
cout << st.size() << '\n';
```

### `swap()`

```cpp
stack<int> a, b;
a.push(1);
b.push(100);
a.swap(b);
// a.top() == 100; b.top() == 1
```

## 4. Complete runnable example

```cpp
#include <iostream>
#include <stack>
using namespace std;

int main() {
    stack<int> st;

    st.push(10);
    st.push(20);
    st.push(30);

    cout << "Size: " << st.size() << '\n';         // 3
    cout << "Top: " << st.top() << '\n';           // 30

    st.pop();
    cout << "Top after pop: " << st.top() << '\n'; // 20

    cout << boolalpha;
    cout << "Empty? " << st.empty() << '\n';       // false

    cout << "Top to bottom: ";
    while (!st.empty()) {
        cout << st.top() << ' ';
        st.pop();
    }
    cout << '\n';
}
```

Output:

```text
Size: 3
Top: 30
Top after pop: 20
Empty? false
Top to bottom: 20 10
```

The last line prints the elements remaining after `30` was popped.

## 5. Stack of pairs and other types

### Stack of pairs

Use a pair when each stack item needs two related values, such as `{value, index}`, `{row, column}`, or `{frequency, value}`.

```cpp
stack<pair<int, int>> st;

st.push({10, 0});
st.push({20, 1});
st.emplace(30, 2);

if (!st.empty()) {
    cout << st.top().first << '\n';  // 30
    cout << st.top().second << '\n'; // 2
}
```

- `.first` accesses the first item.
- `.second` accesses the second item.

Process a pair safely:

```cpp
while (!st.empty()) {
    auto p = st.top();
    cout << "value = " << p.first
         << ", index = " << p.second << '\n';
    st.pop();
}
```

With C++17 or later, structured bindings are convenient:

```cpp
auto [value, index] = st.top();
```

Use this only while the stack is non-empty.

### Other useful types

```cpp
stack<pair<int, char>> s1;
stack<pair<string, int>> s2;
stack<vector<int>> s3;
stack<array<int, 2>> s4;
stack<stack<int>> s5; // a stack whose elements are themselves stacks
```

A stack can store any suitable type, including custom structs and classes.

## 6. Traversal, copying, and clearing

`std::stack` has no `begin()`, `end()`, or `operator[]`. To process every element, repeatedly inspect and remove the top.

### Drain the original stack

```cpp
while (!st.empty()) {
    cout << st.top() << ' ';
    st.pop();
}
```

This empties `st`.

### Traverse a copy and preserve the original

```cpp
stack<int> temp = st;
while (!temp.empty()) {
    cout << temp.top() << ' ';
    temp.pop();
}
```

Copying a stack of `n` elements takes O(n) time and O(n) additional memory.

### Clear a stack

There is no `st.clear()` member. Use:

```cpp
while (!st.empty()) {
    st.pop();
}
```

This takes O(n) time.

### Reverse a sequence using a stack

```cpp
vector<int> reverseUsingStack(const vector<int>& arr) {
    stack<int> st;
    for (int x : arr) {
        st.push(x);
    }

    vector<int> reversed;
    while (!st.empty()) {
        reversed.push_back(st.top());
        st.pop();
    }
    return reversed;
}
```

Time: O(n). Additional storage: O(n).

## 7. What `std::stack` supports and does not support

| Task | Supported? | Explanation / alternative |
|---|---|---|
| Insert at top | Yes | `push()` or `emplace()` |
| Read top | Yes | `top()` |
| Remove top | Yes | `pop()` |
| Check size/empty | Yes | `size()`, `empty()` |
| Indexing like `st[0]` | No | Use `vector` or `deque` |
| Iterators like `st.begin()` | No | Use another container if iteration is needed |
| Range-based loop over stack | No | Use a `while` loop |
| Search arbitrary element | No direct operation | Use another container or pop a copy |
| Access bottom directly | No | Use a different design/container |
| Sort the stack directly | No | Copy to a sortable container or use a stack-specific algorithm |

Choose `std::stack` when the algorithm naturally needs access only to the top. Choose `vector` or `deque` when random access or iteration is important.

## 8. Underlying containers

By default, `std::stack<T>` uses `std::deque<T>`.

```cpp
stack<int> s1;                  // default underlying container: deque
stack<int, deque<int>> s2;
stack<int, vector<int>> s3;
stack<int, list<int>> s4;
```

The underlying container must support the operations required by the adaptor, including `back()`, `push_back()`, and `pop_back()`. The container's element type must match the stack's element type.

## 9. Important DSA patterns

### A. Balanced parentheses

Idea: push opening brackets. For each closing bracket, ensure the stack is non-empty and the top bracket matches, then pop.

```cpp
bool isValid(string s) {
    stack<char> st;

    for (char c : s) {
        if (c == '(' || c == '[' || c == '{') {
            st.push(c);
        } else if (c == ')' || c == ']' || c == '}') {
            if (st.empty()) return false;

            char top = st.top();
            st.pop();

            if ((c == ')' && top != '(') ||
                (c == ']' && top != '[') ||
                (c == '}' && top != '{')) {
                return false;
            }
        } else {
            // This version ignores non-bracket characters.
            continue;
        }
    }

    return st.empty();
}
```

Time: O(n). Space: O(n). If input is guaranteed to contain only brackets, the non-bracket handling can be simplified.

### B. Reverse a string

```cpp
string reverseString(string s) {
    stack<char> st;
    for (char c : s) st.push(c);

    string result;
    while (!st.empty()) {
        result += st.top();
        st.pop();
    }
    return result;
}
```

The stack operations take O(n) total time and O(n) space. String growth can add allocation overhead; reserve capacity or use a direct reverse algorithm when a stack is not required.

### C. Next Greater Element (monotonic stack)

For every array element, find the first greater element to its right. Return `-1` if none exists.

```cpp
#include <vector>
#include <stack>
using namespace std;

vector<int> nextGreater(const vector<int>& arr) {
    int n = static_cast<int>(arr.size());
    vector<int> ans(n, -1);
    stack<int> st; // stores indices

    for (int i = n - 1; i >= 0; --i) {
        while (!st.empty() && arr[st.top()] <= arr[i]) {
            st.pop();
        }

        if (!st.empty()) {
            ans[i] = arr[st.top()];
        }
        st.push(i);
    }
    return ans;
}
```

Example: `{4, 5, 2, 10}` gives `{5, 10, 10, -1}`.

Time: O(n), space: O(n). Each index is pushed once and popped at most once.

## 10. Monotonic stack templates

A **monotonic stack** maintains increasing or decreasing order of values (or values referenced by stored indices).

These snippets assume the stack stores indices and `arr[st.top()]` accesses the corresponding value.

### Next Greater Element to the right

Scan right to left. Pop elements that are less than or equal to the current value:

```cpp
while (!st.empty() && arr[st.top()] <= arr[i]) {
    st.pop();
}
```

### Next Smaller Element to the right

Scan right to left. Pop elements that are greater than or equal to the current value:

```cpp
while (!st.empty() && arr[st.top()] >= arr[i]) {
    st.pop();
}
```

### Previous Greater Element to the left

Scan left to right. Pop elements that are less than or equal to the current value:

```cpp
while (!st.empty() && arr[st.top()] <= arr[i]) {
    st.pop();
}
```

### Previous Smaller Element to the left

Scan left to right. Pop elements that are greater than or equal to the current value:

```cpp
while (!st.empty() && arr[st.top()] >= arr[i]) {
    st.pop();
}
```

Equality conditions matter. Decide whether the problem asks for strictly greater/smaller or allows equality.

Typical problems:

- Next Greater Element
- Next Smaller Element
- Previous Greater/Smaller Element
- Daily Temperatures
- Stock Span
- Largest Rectangle in Histogram
- Sum of Subarray Minimums/Maximums

## 11. Complexity reference

| Operation / algorithm | Time | Extra space |
|---|---:|---:|
| `push`, `emplace`, `top`, `pop`, `empty`, `size` | O(1) typical | O(1) per operation |
| Push n elements | O(n) | O(n) elements stored |
| Drain/print n elements | O(n) | O(1) if only printing |
| Copy a stack of n elements | O(n) | O(n) |
| Clear n elements with repeated `pop()` | O(n) | O(1) additional |
| Reverse n values using a stack | O(n) | O(n) |
| Balanced parentheses | O(n) | O(n) |
| Standard monotonic-stack pass | O(n) | O(n) |

The stack's stored elements require O(n) memory. Complexity assumes typical standard-container behavior and does not include unusually expensive element constructors or destructors.

## 12. Common mistakes

1. Calling `top()` or `pop()` when the stack is empty. Check `!st.empty()` first.
2. Expecting `pop()` to return a value. Save `st.top()` before popping.
3. Trying to use `st[i]`, `st.begin()`, or a range-based loop.
4. Assuming the stack is sorted. LIFO order does not imply sorted order.
5. Using a stack when random access is needed.
6. Forgetting to pop after processing the top in a draining loop, causing an infinite loop.
7. Storing values when the algorithm also needs positions; use indices or pairs when appropriate.
8. Getting equality conditions wrong in monotonic-stack problems. Distinguish strictly greater/smaller from greater/smaller-or-equal.
9. Keeping a reference from `top()` after popping that element. Copy the value first if you need it later.
10. Assuming stack operations are thread-safe for concurrent access without synchronization.

## 13. Practice checklist

- [ ] Explain LIFO with an example.
- [ ] Declare stacks for `int`, `char`, `string`, and `pair<int, int>`.
- [ ] Use `push()`, `emplace()`, `top()`, `pop()`, `empty()`, and `size()`.
- [ ] Explain why `pop()` returns no value.
- [ ] Traverse a stack from top to bottom.
- [ ] Preserve the original by traversing a copy.
- [ ] Clear a stack using a loop.
- [ ] Solve Valid Parentheses.
- [ ] Solve Next Greater Element.
- [ ] Recognize monotonic-stack patterns.
- [ ] State time and space complexity.

## 14. Minimal template

Memorize this template for DSA practice:

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    stack<int> st;

    st.push(5);
    st.push(10);

    if (!st.empty()) {
        cout << st.top() << '\n'; // 10
        st.pop();
    }

    cout << st.size() << '\n';  // 1
    cout << st.empty() << '\n'; // 0 (false)

    while (!st.empty()) {
        cout << st.top() << ' ';
        st.pop();
    }
    cout << '\n';
}
```

---

**Final rule:** Use `std::stack` when you need LIFO access to the top. Remember the core sequence: **check `empty()` → read `top()` → process it → `pop()`**.

For standard-library details, see [cppreference: `std::stack`](https://en.cppreference.com/w/cpp/container/stack).
