<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:1f6feb&height=160&section=header&text=Custom%20C%20Pre-Processor&fontSize=32&fontColor=ffffff&fontAlignY=40&desc=Rebuilding%20the%20C%20toolchain%20from%20scratch&descAlignY=62&descSize=15" width="100%"/>

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![Compilers](https://img.shields.io/badge/Compilers-4B0082?style=flat-square)
![Status](https://img.shields.io/badge/Status-Learning_Project-1f6feb?style=flat-square)

</div>

## About

A from-scratch implementation of a **C preprocessor**, built to understand how the first stage of the C compilation pipeline actually works before the compiler ever sees a token.

The goal isn't to replace `cpp` — it's to *know thy toolchain*: strip comments, expand macros, and resolve includes exactly the way a real preprocessor does, one directive at a time.

## Directives Implemented

| Directive | Behavior |
|---|---|
| `#include` | Resolves and inlines header file contents |
| `#define` | Object-like and function-like macro definitions |
| Macro expansion | Recursive substitution of defined identifiers in source text |
| Comment stripping | Removes `//` and `/* */` comments before expansion |

## Why This Project

Most C developers use `#include` and `#define` daily without ever seeing what the preprocessor does to their source file. This project peels that layer back — implementing macro expansion and include resolution manually surfaces the edge cases (recursive macros, token pasting, include guards) that the standard toolchain quietly handles.

## Tech Stack

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![GCC](https://img.shields.io/badge/GCC-A42E2B?style=flat-square&logo=gnu&logoColor=white)

## Author

<div align="center">

**Thanmai Venkat** — Embedded Systems / Firmware Engineer

<a href="https://www.linkedin.com/in/thanmaivenkat/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="https://github.com/ThanmaiVenkat"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" /></a>

</div>
