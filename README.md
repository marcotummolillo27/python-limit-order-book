# Python Limit Order Book

A simplified Limit Order Book (LOB) and matching engine implemented in Python, exploring the fundamentals of electronic trading and financial market microstructure.

## Project Overview

A Limit Order Book organises buy and sell orders according to price and time priority. This project implements a simplified version of that mechanism, allowing incoming orders to interact with existing liquidity and generate trades.

## Features

- **Limit Orders:** Submit buy and sell orders at specified prices.
- **Order Matching:** Automatically match incoming orders against compatible orders on the opposite side.
- **Price-Time Priority:** Prioritise the best available price and apply FIFO ordering at each price level.
- **Trade Execution:** Record execution prices, quantities and order identifiers.
- **Market Orders:** Simulate market orders through executable limit prices.
- **Market Depth:** Display available liquidity across bid and ask price levels.
- **Order Cancellation:** Remove outstanding orders from the book.

## Visual Demonstrations

### 1. Initial Order Book

![Initial order book](images/lob_01_order_book.png)

### 2. Order Matching Mechanism

![Order matching](images/lob_02_order_matching.png)

### 3. Trade Execution Report

![Trade execution](images/lob_03_execution_report.png)

## Technologies

- Python
- Object-Oriented Programming
- Data Structures
- Queues and Dictionaries
- Algorithms

## Running the Project

Clone the repository:

```bash
git clone https://github.com/marcotummolillo27/python-limit-order-book.git
```

Navigate into the project directory:

```bash
cd python-limit-order-book
```

Run the implementation:

```bash
python3 order_book.py
```

## Future Development

Planned improvements include:

- A graphical order book interface.
- More comprehensive order validation and matching tests.
- Simulated order flow and market activity.
- Bid-ask spread and liquidity analysis.
- Performance optimisation.

## Motivation

This project is part of my exploration of the intersection between programming, quantitative finance and financial market microstructure.

I aim to develop a deeper understanding of how electronic exchanges operate and how algorithms manage liquidity and execute trades.

---

**Author:** Marco Tummolillo

**Repository:** [Python Limit Order Book](https://github.com/marcotummolillo27/python-limit-order-book)
