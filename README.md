# strextra – A Custom C++ String Search Library

A small C++ library that recreates string searching from scratch, with tests for tricky edge cases.

## Overview
Strextra provides a custom find() function that searches a string for either a single character or a whole substring. It returns the position of the first match, or -1 if there isn't one.

<img width="599" height="126" alt="Screenshot 2026-11-29 221540" src="https://github.com/user-attachments/assets/1fe4da01-ac5f-4de8-ad2b-cdf5da8173ee" />

*Running the program: each search and the position it returns.*

## How It Works
The library uses **function overloading**: two functions share the name find(), and C++ picks the right one based on whether you pass a char or a string. 
The character version loops through the string and returns the first matching index. The substring version checks every possible starting position and compares a slice of the string using substr().

<img width="523" height="211" alt="Screenshot 2026-11-29 221605" src="https://github.com/user-attachments/assets/bfa3cc24-1219-485b-add9-eb27458e46a8" />

<img width="814" height="436" alt="Screenshot 2026-11-29 221612" src="https://github.com/user-attachments/assets/6c9b12d4-153f-4e95-a130-e582ca7c0533" />

*The two overloaded versions of find() in strextra.h.*

## Testing
The program uses assert statements to check expected results, including:
- Finding a character, a space, and a full word
- Substrings that don't exist (should return -1)
- A tricky overlap case: finding "112" inside "11112", where the first attempts partially match before failing

## Challenges & What I Learned
The hardest part was the edge cases. An empty substring or one longer than the main string has to return -1 right away. That check also prevents a subtle bug: str.size() - substring.size() uses unsigned numbers, so if the substring were longer, 
the result would wrap around to a huge number instead of going negative.

## How to Run It
    g++ NowWhereDidIPutThat.cpp -o strextra
    ./strextra

## Future Improvements
- Find all occurrences instead of just the first and add a counter to it
- Add case-insensitive search
- Pass strings by const& to avoid unnecessary copies
