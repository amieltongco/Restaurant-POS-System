# Restaurant-POS-System

A console-based Point-of-Sale (POS) system for **Shichiha Sushi and Dessert House**, written in C. It lets a restaurant manager open the store for the day, seat customers, take and update orders, print bills and receipts, and close the restaurant with an end-of-day summary.

This is the final project for **CCPROG1** (Logic Formulation and Introductory Programming) at De La Salle University (DLSU).

- **Version:** 1.1.0
- **Last modified:** August 20, 2026
- **Language:** C
- **Platform:** Windows (uses `windows.h` for `Sleep()`)

---

## Features

- **Password-protected initialization** (password: `123`)
- **Date entry with validation**, including leap-year handling (format `YYYYMMDD`)
- **Daily menu setup**: choose which items are available today and set the stock of each (0-99). At least two menu items must be selected.
- **Customizable prices** per menu item for the day
- **Live restaurant floor display**: an ASCII layout of all 8 tables, showing the number of customers and the orders of each table
- **Seat Customer**: a random group of 1-5 customers arrives, and the manager picks an available table
- **Update Order**: add, overwrite, or remove an item's quantity (0-9) per table, with stock automatically deducted or returned
- **Out-of-stock warnings** shown on the main screen
- **Bill Out**: shows the table's orders, prints the bill, accepts cash payment (rejects insufficient amounts), then prints an official-style receipt with change, item count, and 12% VAT breakdown (VATable, VAT-Exempt, Zero-Rated)
- **Close Restaurant**: only allowed when all tables are empty and the password is confirmed. Shows an end-of-day summary:
  - Opening time, closing time, and total time opened
  - Total earnings and total number of customers
  - Average earnings per customer
  - Total items sold, with a breakdown per item
  - Unsold stocks per item

---

## Project Restrictions

As required by the course, this project follows the programming restrictions set for CCPROG1. The program **does not use**:

- **Arrays**
- **Structures (`struct`)**
- **Any other concept, construct, or features not discussed in class**

The program only relies on concepts covered in class: variables and data types, operators, conditional statements (`if`/`else`, `switch`), loops (`for`, `while`, `do-while`), functions, pointers (pass-by-reference), and basic standard-library functions for input/output, math, and time.

Because of these restrictions, all table, order, and stock data is **encoded into integer variables** using digit manipulation. See [How the Data Is Stored](#how-the-data-is-stored-no-arrays-or-structs).

---

## Project Structure

```
Restaurant-POS-System/
├── main.c          # Program entry point and main loop
├── restaurant.c/.h # Initialization, date validation, pricing, seating, closing summary
├── table.c/.h      # Table helpers and the Update Order logic
├── menu.c/.h       # Menu item selection and stock counting helpers
├── billOut.c/.h    # Bill Out screen and bill printing
├── display.c/.h    # All display functions (terminal layout, receipt, date/time, warnings)
└── README.md
```

| File | Responsibility |
|------|----------------|
| `main.c` | Declares all state variables, runs the main menu loop, and routes the manager's choices |
| `restaurant.c` | `displayInitializeScreen`, `isDateValid`, `isLeapYear`, `modifyMenuPrice`, `seatCustomer`, `closeRestaurant`, `getTime`, `randomizeNumber` |
| `table.c` | `getCustomer`, `checkTableAvailability`, `generateAvailabilityBinary`, `updateTableOrder` |
| `menu.c` | `chooseMenuItems`, `getMenuIndex`, `countMenuStocks`, `countTotalStocks` |
| `billOut.c` | `billOut`, `printBill` |
| `display.c` | `printLine`, `displayDate`, `displayTime`, `displayMenu`, `displayAvailableTables`, `printOrders`, `displayTerminal`, `displayUpdateOrderScreen`, `displayReceipt`, `displayWarnings` |

---

## Getting Started

### Requirements

- A **Windows** machine (the program uses `windows.h`)
- A C compiler such as **GCC (MinGW)**

### Compile

```bash
gcc main.c billOut.c display.c menu.c restaurant.c table.c -o pos -lm
```

> The `-lm` flag links the math library (the program uses `pow()`).

### Run

```bash
pos
```

---

## How to Use

### 1. Initialization

1. Enter the password: `123`
2. Enter today's date in `YYYYMMDD` format (e.g., `20260820`)
3. Choose the available menu items and their stocks (select at least two, then press `0` to confirm)
4. Optionally change the price of each available item, then press `0` to confirm

### 2. Main Terminal

The main screen shows the floor layout of all 8 tables and four options:

| Option | Action |
|--------|--------|
| `[1] Seat Customer` | A random group of 1-5 customers arrives. Choose an available table to seat them. |
| `[2] Update Order` | Choose an occupied table, then add or modify its orders (quantity 0-9 per item). |
| `[3] Bill Out` | Choose an occupied table with orders, print the bill, enter the cash received, and show the receipt. |
| `[4] Close Restaurant` | Available only when all tables are empty. Confirm with the password to view the end-of-day summary. |

### 3. Sample Flow

1. Seat a group of customers at Table 3
2. Update the order of Table 3 (e.g., 2 Sushi, 1 Matcha)
3. Bill out Table 3 and enter the cash received
4. Press `[4]` to close the restaurant once all tables are cleared

---

## How the Data Is Stored (No Arrays or Structs)

Since arrays and structs are not allowed, the program packs information into plain `int` variables and reads it back using `/` and `%`.

### Table variables (`nTable1` ... `nTable8`)

Each table is a single integer:

- `0` means the table is empty.
- The **leading digit** (1-5) is the number of customers seated.
- Each order is appended as **two digits**: `[menu item][quantity]`.

| Menu code | Item |
|-----------|--------|
| `1` | Sushi |
| `2` | Matcha |
| `3` | Mochi |

**Example:** `31224` means 3 customers, then Sushi x2 (`12`), then Matcha x4 (`24`).

### Store menu items and stocks (`nStoreMenuItems`)

A single integer holds up to three menu items, each as **three digits**: `[menu item][stock (2 digits)]`.

**Example:** `1050 2020` is conceptually Sushi with 50 stocks and Matcha with 20 stocks, packed into one number.

### Table availability (`generateAvailabilityBinary`)

An 8-digit number of `1`s and `0`s, where each digit represents one table (`1` = empty, `0` = occupied). A value of `11111111` means every table is empty, which is the condition for closing the restaurant.

---

## Menu and Pricing

| Item | Default Price (Php) | Max Stock | Max Order per Table Entry |
|--------|--------------------|-----------|---------------------------|
| Sushi | 159.00 | 99 | 9 |
| Matcha | 170.00 | 99 | 9 |
| Mochi | 99.00 | 99 | 9 |

Prices can be overwritten by the manager during initialization. VAT is computed at **12%** (inclusive in the total shown on the receipt).

---

## Known Limitations

- **Windows only**, since `windows.h` is used for `Sleep()`.
- Time is computed from `time(NULL)` at a fixed UTC+8 offset and stored in an `int`, so it is only valid before the year 2038.
- Input handling assumes numeric input at prompts; entering letters where numbers are expected is not handled.
- Each order quantity is limited to 0-9 per entry, and each table holds at most three distinct menu items (3 menu items on the menu).

---

## Acknowledgements

- Bro Code ([YouTube tutorial](https://www.youtube.com/watch?v=xND0t1pr3KY))

---

## License and Academic Use

This project was developed for the course CCPROG1 at DLSU. It is made available as-is for portfolio and educational purposes. All rights to original coursework specifications and course materials remain with the institution.

**Programmed by:** Amiel S. Tongco, DLSU
