# Dynamic Array Query Processor in C++

## 🚀 Project Overview
This repository contains an optimized C++ program designed to handle dynamic array operations and real-time point-queries efficiently. It processes multiple input queries to either retrieve or update elements inside an array using a 0-indexed approach.

## ⚡ Performance Optimizations
* **Fast I/O Operations:** Utilizes `ios_base::sync_with_stdio(false);` and `cin.tie(nullptr);` to untie C++ streams from C standard streams, significantly reducing execution time for heavy input/output datasets.
* **Memory Safety:** Implements strict boundary checking (`index >= 0 && index < n`) to prevent segmentation faults and out-of-bounds memory corruption.

## 🛠️ Query Types Supported
1. **Type 1 (Point Query):** Fetches and outputs the value at a specific 1-based index (`index--`).
2. **Type 2 (Point Update):** Updates the value at a specific 1-based index with a new user-defined integer.

## 💻 How to Compile and Run
Ensure you have a GCC compiler installed, then execute:
```bash
g++ -O3 main.cpp -o query_processor
./query_processor
