# Generics Data Structures

A comprehensive collection of generic data structure implementations in C, providing type-safe operations for multiple data types through a unified interface.

## Description

Generics Data Structures is a C library that implements fundamental data structures with generic type support. Unlike traditional C data structures that are tied to specific types, this library uses void pointers and type flags to handle multiple data types (int, char, float, string, long, double) within the same data structure implementation.

The library provides header-only implementations that can be easily included in any C project, offering a clean API for common data structure operations without the need for code duplication or complex template systems.

## Why This Library?

### The Need
C lacks built-in generic programming features like C++ templates. Developers typically have to:
- Write separate implementations for each data type
- Use complex macro systems that are hard to debug
- Cast everything to void* and lose type safety
- Duplicate code extensively

### The Solution
This library provides:
- **Type Safety**: Uses bit flags to track data types at runtime
- **Code Reusability**: Single implementation handles multiple types
- **Memory Safety**: Proper allocation and deallocation functions

## Features

- **Singly Linked List**: Insert, delete, search, reverse operations
- **Doubly Linked List**: Bidirectional traversal with all list operations
- **Stack**: LIFO operations with dynamic expansion support
- **Queue**: FIFO operations for sequential data processing
- **Binary Tree**: Generic binary tree with traversal methods
- **Binary Search Tree**: Ordered binary tree with search operations
- **HashSet**: Hash-based set for O(1) average case lookups
- **Utils**: Sorting algorithms and utility functions

## Supported Data Types

The library supports the following data types through type flags:

| Type | Flag Value | Description |
|------|------------|-------------|
| int | `0` (int_f) | Integer values |
| char | `1` (char_f) | Character values |
| float | `2` (float_f) | Floating-point values |
| string | `3` (str_f) | String values (char*) |
| long | `4` (long_f) | Long integer values |
| double | `5` (double_f) | Double precision values |

## Installation

Simply copy the header files to your project directory and include them:

```c
#include "Singly_Linked_List.h"
#include "Doubly_Linked_List.h"
#include "Stack.h"
#include "Queue.h"
#include "Binary_tree.h"
#include "Binary_Search_tree.h"
#include "Hashset.h"
#include "utils.h"
```

## Usage Examples

### Singly Linked List

```c
#include "Singly_Linked_List.h"
#include <stdio.h>

int main() {
    Node *head = NULL;
    
    // Add integers
    int a = 10, b = 20, c = 30;
    add_beggining(&head, &a, 0);  // 0 = int_f
    add_end(&head, &b, 0);
    add_end(&head, &c, 0);
    
    // Print list
    printlist(head);  // Output: /HEAD/ -> < 10 > -> < 20 > -> < 30 > -> /TAIL/
    
    // Delete element
    int to_delete = 20;
    delete_elem(&head, &to_delete);
    
    // Reverse list
    reverse_list(&head);
    
    // Clean up
    dealloc_list(&head);
    return 0;
}
```

### Doubly Linked List

```c
#include "Doubly_Linked_List.h"
#include <stdio.h>

int main() {
    Node_d *head = NULL;
    
    // Add strings
    char *str1 = "Hello", *str2 = "World", *str3 = "Generics";
    add_beggining(&head, str1, 3);  // 3 = str_f
    add_end(&head, str2, 3);
    add_end(&head, str3, 3);
    
    // Pretty print
    prettyprintlist(head);
    
    // Insert after specific element
    char *new_str = "Data";
    insert_after(&head, new_str, 3, str2);
    
    // Reverse
    reverse_list(&head);
    
    // Clean up
    dealloc_list(&head);
    return 0;
}
```

### Stack

```c
#include "Stack.h"
#include <stdio.h>

int main() {
    Stack *stack = init_stack(10);
    
    // Push various types
    int x = 42;
    char c = 'A';
    float f = 3.14f;
    
    push(stack, &x, 0);  // int
    push(stack, &c, 1);  // char
    push(stack, &f, 2);  // float
    
    // Peek at top element
    void *top = peek(stack);
    
    // Pop elements
    void *popped = pop(stack);
    
    // Print stack
    printStack(stack);
    prettyprintstack(stack);
    
    // Check if full/empty
    if (is_full(stack)) printf("Stack is full\n");
    if (is_empty(stack)) printf("Stack is empty\n");
    
    // Expand stack if needed
    expand_stack(&stack);
    
    // Clean up
    deallocate(&stack);
    return 0;
}
```

### Queue

```c
#include "Queue.h"
#include <stdio.h>

int main() {
    Queue *queue = init_queue();
    
    // Enqueue elements
    int a = 1, b = 2, c = 3;
    enque(queue, &a, 0);
    enque(queue, &b, 0);
    enque(queue, &c, 0);
    
    // Print queue
    print_queue(queue);
    
    // Dequeue
    deque(queue);
    
    // Check if empty
    if (is_empty(queue)) printf("Queue is empty\n");
    
    // Clean up
    deallocate_queue(&queue);
    return 0;
}
```

### Binary Tree

```c
#include "Binary_tree.h"
#include <stdio.h>

int main() {
    // Create root with integer
    int root_val = 10;
    Node_t *root = init_node(&root_val, 0);
    
    // Add children
    int left_val = 5, right_val = 15;
    add_left(root, &left_val, 0);
    add_right(root, &right_val, 0);
    
    // Add child to specific node
    int new_val = 7;
    int found = 0;
    addchild(&root, &left_val, &new_val, 0, &found);
    
    // Traversals
    printf("Inorder: ");
    inorder(root);
    printf("\n");
    
    printf("Preorder: ");
    preorder(root);
    printf("\n");
    
    printf("Postorder: ");
    postorder(root);
    printf("\n");
    
    // Pretty print
    prettyprint_tree(root, "", 0);
    
    // Get tree properties
    int height = get_height(root);
    int size = get_size(root);
    printf("Height: %d, Size: %d\n", height, size);
    
    // Clean up
    dealloc_tree(&root);
    return 0;
}
```

### Binary Search Tree

```c
#include "Binary_Search_tree.h"
#include <stdio.h>

int main() {
    // Initialize BST
    Node_Bst *root = init_tree(50);
    
    // Insert values
    insert(root, 30);
    insert(root, 70);
    insert(root, 20);
    insert(root, 40);
    
    // Search
    if (find(root, 40)) {
        printf("Found 40 in tree\n");
    }
    
    // Print (inorder traversal)
    printf("Tree contents: ");
    print(root);
    printf("\n");
    
    // Note: Manual memory management needed for BST
    free(root);
    return 0;
}
```

### HashSet

```c
#include "Hashset.h"
#include <stdio.h>

int main() {
    // Initialize hashset with size 10
    Node_h **hashset = init_set(10);
    
    // Add integers
    int x = 10, y = 20, z = 30;
    add(hashset, &x, 0);  // 0 = int flag
    add(hashset, &y, 0);
    add(hashset, &z, 0);
    
    // Add strings
    char *str = "hello";
    add(hashset, str, 1);  // 1 = string flag
    
    // Check if element exists
    if (in_set(hashset, &x)) {
        printf("Found element in set\n");
    }
    
    // Print hashset
    print_set(hashset);
    
    // Find element
    void *found = find_hash(hashset, &y, 0);
    
    // Clean up
    free_hashset(hashset);
    return 0;
}
```

### Utils (Sorting and Searching)

```c
#include "utils.h"
#include <stdio.h>

int main() {
    int arr[] = {64, 34, 25, 12, 22, 11, 90};
    int n = sizeof(arr) / sizeof(arr[0]);
    
    printf("Original array: ");
    print_array(arr, n);
    
    // Insertion sort (ascending)
    insertion_sort(arr, n, 1);
    printf("After insertion sort: ");
    print_array(arr, n);
    
    // Binary search
    int to_find = 25;
    int index = binary_search(arr, n, to_find);
    if (index != -1) {
        printf("Found %d at index %d\n", to_find, index);
    }
    
    // Merge sort
    merge_sort(arr, n, 0);  // descending
    printf("After merge sort (descending): ");
    print_array(arr, n);
    
    // Concatenate arrays
    int arr2[] = {100, 200};
    int *concatenated = concat(arr, arr2, n, 2);
    printf("Concatenated: ");
    print_array(concatenated, n + 2);
    free(concatenated);
    
    return 0;
}
```

## API Reference

### Type Flags

```c
#define int_f    0b000001  // 0 - Integer
#define char_f   0b000010  // 1 - Character
#define float_f  0b000100  // 2 - Float
#define str_f    0b001000  // 3 - String
#define long_f   0b010000  // 4 - Long
#define double_f 0b100000  // 5 - Double
```

### Common Operations

Most data structures support these operations:
- **Initialization**: `init_*()` functions
- **Insertion**: `add_*()`, `push()`, `enque()`, `insert()`
- **Deletion**: `delete_*()`, `pop()`, `deque()`, `remove()`
- **Search**: `find()`, `search()`, `in_set()`
- **Traversal**: `print_*()`, `traverse()`
- **Memory Management**: `dealloc_*()`, `free_*()`

## Memory Management


```c
// Linked Lists
dealloc_list(&head);

// Stack
deallocate(&stack);

// Queue
deallocate_queue(&queue);

// Trees
dealloc_tree(&root);

// HashSet
free_hashset(hashset);
```

## Compilation

Compile your program with the header files:

```bash
gcc your_program.c -o your_program
```

## Limitations

- **Manual Memory Management**: Users must handle allocation/deallocation
- **Type Restrictions**: Limited to the 6 predefined types

## Contributing

Contributions are welcome! Please ensure:
- Code follows existing style
- Memory management is handled correctly
- All data types are supported
- Examples are provided for new features

## Author

Created to provide generic data structure capabilities in C without external dependencies.
