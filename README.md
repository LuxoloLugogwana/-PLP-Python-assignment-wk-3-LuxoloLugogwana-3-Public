This Python script provides a function to calculate the final price of an item after applying a discount, and includes a user interface to input values and see the results.

Function Description
calculate_discount(price, discount_percent)
This function calculates the final price after applying a discount if the discount meets the minimum threshold.

Parameters:

price (float): The original price of the item

discount_percent (float): The discount percentage to be applied (0-100)

Returns:

The final price after discount if discount is 20% or higher

The original price if discount is less than 20%

Logic:

Checks if the discount percentage is 20% or higher

If yes, calculates the discount amount and subtracts it from the original price

If no, returns the original price unchanged

How to Use
Run the script in a Python environment

When prompted, enter:

The original price of the item (as a number)

The discount percentage (as a number between 0-100)

The program will display either:

The final price after discount (if discount was 20% or higher)

The original price (if discount was less than 20%)

Example Usage
text
Enter the original price of the item: 100
Enter the discount percentage: 25

The final price after 25% discount is: 75.0
text
Enter the original price of the item: 50
Enter the discount percentage: 15

No discount applied. The price remains: 50

Notes
The script handles numeric inputs only (invalid inputs will raise errors)

Discount percentage should be entered as a number (e.g., 20 for 20%)
