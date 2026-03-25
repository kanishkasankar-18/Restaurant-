# Restaurant-
# Restaurant Menu
menu = {
    "Burger": 120,
    "Pizza": 250,
    "Pasta": 180,
    "Sandwich": 100,
    "Coffee": 80
}

# Display Menu
print("🍽️ Welcome to Our Restaurant 🍽️")
print("\nMenu:")
for item, price in menu.items():
    print(f"{item} - ₹{price}")

total_bill = 0

while True:
    order = input("\nEnter the item you want to order (or 'done' to finish): ")

    if order.lower() == "done":
        break

    elif order in menu:
        quantity = int(input(f"Enter quantity of {order}: "))
        cost = menu[order] * quantity
        total_bill += cost
        print(f"{order} x {quantity} added to your order. Cost = ₹{cost}")

    else:
        print("❌ Item not available. Please choose from the menu.")

# Final Bill
print("\n🧾 Total Bill = ₹", total_bill)
print("🙏 Thank you! Visit again.")