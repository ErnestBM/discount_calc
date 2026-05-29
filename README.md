# Discount Calculator

A simple desktop app to calculate the final price after applying a discount, built with Python and Tkinter.

## About

A GUI application where users input the original price, discount percentage, and quantity, then get the total price after discount is applied.

## How It Works

1. User enters **unit price** (Rp), **discount** (%), and **quantity**
2. Subtotal is calculated: `total = price × quantity`
3. Discount amount is calculated: `discount_amount = total × (discount / 100)`
4. Final price: `final_price = total - discount_amount`

Input validation:
- Values cannot be negative
- Discount cannot exceed 100%
- All inputs must be valid numbers

## Running Locally

**Requirement:** Python 3.x (Tkinter is included with Python by default)

```bash
python3 calculator.py
```
