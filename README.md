Shopping Cart System

A simple C++ console-based shopping cart application that allows users to browse products, add items to cart, and generate receipts.
Features

Browse product catalog
Add items to shopping cart with quantities
View current cart contents
Checkout and generate receipt file
Load products from external file or use default catalog

Requirements

C++ compiler with C++11 support or higher
Standard C++ libraries

Compilation

g++ -o shopping_cart main.cpp

Usage
Run the compiled executable:

./shopping_cart
```

### Menu Options
1. **Add Item** - Browse catalog and add products to cart
2. **View Cart** - Display current cart items and totals
3. **Checkout** - Generate receipt and clear cart
4. **Exit** - Close application

## Files

- `products.txt` (optional) - Product catalog in format: `id name price`
- `receipt.txt` - Generated receipt after checkout

## Example products.txt
```
1 Laptop 50000
2 Mouse 500
3 Keyboard 1500

Default Catalog
If products.txt is not found, the system uses:

Laptop (Rs. 50000)
Mouse (Rs. 500)
Keyboard (Rs. 1500)