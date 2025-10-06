🧠 Heap Pool Allocator

🚀 Overview

This is a fun and fast memory allocator written in C/C++! It sets up a fixed-size memory pool at startup and manages allocations using a free list and block headers.
Say goodbye to fragmentation and hello to predictable performance!

✨ Features

- Fixed-size memory pool initialized at startup
- Custom `my_malloc(size_t)` and `my_free(void*)` functions
- Free list management using linked blocks
- Metadata headers for each block
- Block splitting and optional coalescing
- Easy to extend and review-friendly

🛠️ Usage


my_init(1024); // Initialize 1KB pool
void* ptr = my_malloc(100); // Allocate 100 bytes
my_free(ptr); // Free the memory

💡 Future Improvements

Thread safety 🧵
Configurable pool sizes 📦
Performance benchmarking 📊





