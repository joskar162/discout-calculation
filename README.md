
# Discount Calculator

This Python program calculates the final price of an item after applying a discount. If the discount percentage is 20% or higher, the discount is applied; otherwise, the original price is returned.

# Features

Prompts the user to enter:

The original price of the item.

The discount percentage.

Applies the discount only if it is 20% or more.

Displays the final price after applying the discount or states that no discount was applied.

# How It Works

The program defines a function calculate_discount(price, discount_percent):

If discount_percent >= 20, it calculates the discount and subtracts it from the original price.

If discount_percent < 20, it returns the original price without changes.

The program asks the user to enter:

The original price (float value).

The discount percentage (float value).

It prints the final price based on the input.



# How to Run

Save the code in a file named discount_calculator.py.

Open a terminal/command prompt in the file's directory.

# Run the program using:

python discount_calculator.py
