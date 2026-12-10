# Dynamic Memory Allocation

To declare an [Array](Arrays.md) in C we must know the size of said array at compile time. However there will be times when the size of the array is unknown at compile time, but might be known at runtime. In order to deal with this, we can use **dynamic memory allocation (DMA)**

## DMA in C

There are two ways of allocating memory dynamicall in C:

### 1. malloc() function

`malloc()` allocates a **contiguous** block of memory and **returns a pointer to the start** of the allocated block.

```c
pointer_t *ptr = malloc(size);
```

- `ptr` contains the address of the **start** of the allocated memory block;
- `size` represents the total number of **bytes** required for the memory block;

```c
int *ptr = malloc(40); // allocate a block of 40 bytes and assign a pointer to point to the beginning
```
