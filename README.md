# Circular Buffer Implementation (C Language)

## Description
This project is a manual implementation of a **Circular Buffer** (Ring Buffer) data structure in C. It was developed as part of the **CE-ESY26** course assignments at **Damascus University (HEMAK)** to demonstrate efficient memory management and pointer manipulation[cite: 1].

## How It Works
Unlike a linear buffer, a Circular Buffer connects the end of the array back to the beginning[cite: 1]. It uses three main components to manage data flow:
* **Head (Write Pointer):** Tracks the index where the next character will be stored[cite: 1].
* **Tail (Read Pointer):** Tracks the index from which the next character will be retrieved[cite: 1].
* **Count:** A counter used to determine if the buffer is full or empty[cite: 1].

## Features
* **Custom Logic:** Built from scratch without using high-level data structure libraries[cite: 1].
* **Overflow Protection:** The `write` function detects when the buffer is full and issues a "Buffer Overflow" warning to prevent data corruption[cite: 1].
* **Underflow Protection:** The `read` function ensures that reading stops and notifies the user with a "Buffer Underflow" message when the buffer is empty[cite: 1].
* **Modulo Arithmetic:** Pointers wrap around to index `0` automatically using the formula `(index + 1) % SIZE`[cite: 1].

## How to Run
1.  **Compile:** Use a C compiler (like GCC) to build the source file:
    ```bash
    gcc prog.c -o Assignment1
    ```
2.  **Execute:** Run the compiled program:
    ```bash
    ./Assignment1
    ```
3.  **Operation:** Enter your name (e.g., **BADER ALDEEN DOKMAK**). The program will append the suffix `"CE-ESY"`, store the string in the buffer, and then display it back to you character by character[cite: 1].

## Testing Scenarios
* **Full Capacity Case:** Tested with a large `SIZE` to ensure the entire name and suffix are correctly stored and retrieved[cite: 1].
* **Limited Capacity Case:** Tested with a small `SIZE` (e.g., 5 or 10) to verify that the program correctly triggers the "Buffer Overflow" message when input exceeds capacity[cite: 1].

## Author
* **BADER ALDEEN DOKMAK** - *Computer Engineering & Automation Student at HEMAK*
