# Stack

The `Stack` class implements a **LIFO (Last-In-First-Out) stack** using a customizable underlying sequence container.  
It is a **template class** and can work with any container type that supports `push_back`, `pop_back`, `back`, `size`, and `empty` operations, such as `SingleList` or `std::deque`.

---

## Key Features

- **Template Class:** `Stack<T, Sequence>` can store any type of data `T` and use any sequence container `Sequence`.
- **LIFO Behavior:** Ensures the last element added is the first one removed.
- **Complete Operator Support:** Equality, inequality, and relational operators.
- **Element Access:** `top()` provides access to the last element.
- **Modifiers:** `push()` to add, `pop()` to remove elements.
- **Utility Functions:** `empty()` and `size()` to inspect the stack state.

---

## Usage Example

```cpp
#include "Stack.hpp"
#include "SingleList.hpp" // or any other compatible sequence
#include <iostream>

int main() {
    Stack<int, SingleList<int>> s;

    // Add elements
    s.push(10);
    s.push(20);
    s.push(30);

    // Print top element
    std::cout << "Top element: " << s.top() << std::endl; // 30

    // Remove top element
    s.pop();
    std::cout << "After pop, top element: " << s.top() << std::endl; // 20

    // Check size
    std::cout << "Stack size: " << s.size() << std::endl; // 2

    // Check if empty
    if (!s.empty()) {
        std::cout << "Stack is not empty." << std::endl;
    }

    return 0;
}
