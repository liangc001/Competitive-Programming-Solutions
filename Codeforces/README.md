# Codeforces Solutions

[![C++](https://img.shields.io/badge/language-C%2B%2B-blue.svg)](https://isocpp.org/)
[![Codeforces](https://img.shields.io/badge/Codeforces-Competitive%20Programming-orange.svg)](https://codeforces.com/)

Personal repository for Codeforces competitive programming contest solutions.

## About

This repository contains my solutions to various Codeforces contests and practice problems. The solutions are organized by date and contest platform.

## Structure

The repository is organized by practice/contest dates:

```
.
├── 10.15/          # October 15 practice
├── 10.3/           # October 3 practice
├── 11.16/          # November 16 practice
├── 2022_2.20/      # February 20, 2022 contest
├── 2023.9.26/      # September 26, 2023 practice
└── ...
```

Each directory typically contains solutions labeled by problem difficulty (A, B, C, D, E, F, etc.):
- `A.cpp` - Problem A (usually easiest)
- `B.cpp` - Problem B
- `C.cpp` - Problem C
- And so on...

## Statistics

- **Total Solutions**: 100+ problems
- **Languages**: C++ (primary)
- **Time Period**: 2022 - 2023

## Code Style

The solutions use standard competitive programming practices:
- Fast I/O: `ios::sync_with_stdio(false); cin.tie(nullptr);`
- Common macros and templates
- Standard algorithms and data structures

## Sample Code

```cpp
#include <bits/stdc++.h>
#define INF 0x3f3f3f3f
using namespace std;

int main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int t;
    cin >> t;
    while(t--){
        // Solution logic here
    }
    return 0;
}
```

## How to Compile and Run

```bash
# Compile
g++ -std=c++17 -O2 -Wall A.cpp -o A

# Run
./A < input.txt
```

## Resources

- [Codeforces Official Website](https://codeforces.com/)
- [Codeforces Problemset](https://codeforces.com/problemset)
- [Competitive Programming Handbook](https://cses.fi/book/book.pdf)

## Progress

This repository tracks my competitive programming journey and improvement over time.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Note

These are personal practice solutions. While I strive for correctness, there may be more optimal solutions available.
