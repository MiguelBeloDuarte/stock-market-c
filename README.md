# Stock Market Simulator

A memory-safe stock market simulator written in C, featuring full company and quote management using linked lists. Built as the final project for the **Linguagens de Programação 1** course at Universidade Lusófona (2025/2026).

## Features

- **Company management:** Add, edit, remove companies with sorted alphabetical insertion
- **Quote management:** Add historical price data with automatic chronological ordering
- **Bulk loading:** Read CSV market files cumulatively
- **Investment recommendations:** Three different strategies (Top Volume, Blue Chips, Bargain Hunters)
- **Bankruptcy detection:** Automatic detection and removal of companies with consistent decline
- **Duplicate handling:** Built-in 1% devaluation rule for duplicate quote dates

## Technical Highlights

- **Pure linked lists:** No static arrays, no fixed-size allocations — everything is dynamic
- **Memory safety:** Validated leak-free with Valgrind across all execution paths
- **Strict compilation:** Compiles cleanly under `-Wall -Wextra -Werror`
- **No external libraries:** Standard C library only (`stdio.h`, `stdlib.h`, `string.h`)
- **Sorted insertion:** Both company list (alphabetical by ticker) and quote lists (chronological)

## Tech Stack

- **Language:** C (C99)
- **Compilation:** GCC
- **Memory verification:** Valgrind

## How to Compile and Run

```bash
gcc -Wall -Wextra -Werror -lc main.c -o stock_market
./stock_market < input_commands.txt
```

## Memory Verification

```bash
valgrind --leak-check=full --show-leak-kinds=all ./stock_market < input_commands.txt
```

Should report: `All heap blocks were freed -- no leaks are possible`

## Command Protocol

The program reads commands from `stdin`:

```
MODE FUNC
LOAD mercado.csv
COMPANY.LIST
QUOTE.ADD AAA 20250101 10 10 10 10 100
INVEST.SUGGEST 5000 1
END
```

See the project specification for the full command list.

## Project Context

Built collaboratively in a 2-person team. Evaluated through automated testing (Pandora platform) and individual defense with on-the-spot code modifications.

## Authors

- Miguel Belo Duarte
- [Nome do colega de grupo]
