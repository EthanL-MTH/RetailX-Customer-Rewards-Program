# RetailX-Customer-Rewards-Program
For this program the task was to create a customer rewards program asking for their loyalty card number, then the price of each product and which category it belongs to after which it finds the amount of points for the sale, writing it to a txt file.

from datetime import date
today = date.today()

basket = []


def loyalty_card_check():
    while True:
        try:
            loyalty_card = int(input("Input the loyalty card number (8 digits): "))
            if 0 < len(str(loyalty_card)) <= 8:
                break
            else:
                print("The loyalty card is not 8 digits, try again.\n")
        except ValueError:
            print("Value error, input numbers only, try again.\n")
    return loyalty_card


def remove_basket():
    print("Select which item you wish to remove: ")
    for i, item in enumerate(basket, 1):
        print(i, item)
    
    while True:
        try:
            selection = int(input(": "))
            while 0 > selection < len(basket):
                print("Invalid selection")
                selection = ("Select which item you wish to remove: ")
            break
        except ValueError:
            print("Invalid selection, enter a valid number:")
    del basket[selection-1]


def get_category():
    while True:
        try:
            category = int(input("""\nSelect the category of the product: 
1. Home electrical
2. Computing and Gaming
3. Accessory and Consumables
: """))
            if category == 1:
                item_category = "Home/Electrical"
                break
            elif category == 2:
                item_category = "Computing/Gaming"
                break
            elif category == 3:
                item_category = "Accessory/Cosmetic"
                break
            else:
                print("Enter a valid category")
        except ValueError:
            print("Value error, please enter a number.\n")
    return item_category


def show_basket():
    if len(basket) < 1:
        print("No items in your basket.")
        return
    else:
        print("Items in basket")
    for item in basket:
        print(f"\nCategory: {item[1]}   Price: {item[0]}   Date Of Sale: {today}")
    print("\n")
                
    delete_item = input("Do you want to remove an item (Y or N): ")
    if delete_item.lower() == "y":
        remove_basket()
    else:
        print("No items will be removed")


def get_platform():
    while True:
        platform = input("""\nSelect a platform to purchase on (1 or 2):
1. Online
2. In Store
: """)
        if platform.lower() == '1':
            return "online"
            break
        elif platform.lower() == '2':
            return "in-store"
            break
        else:
            print("Invalid option, try again")


def shopping():
    item_amount = 1
    prices = []
    while True:
        temp_basket = []
        active_shopping = str(input("\nWould you like to start/continue shopping (Y) or finish/cancel shopping (X), you can also view your basket by typing (B): "))
        
        if active_shopping.lower() == 'y':
            while True:
                try:
                    price = float(input(f"Enter the price of product {item_amount}: £"))
                    if price <= 0:
                        raise ValueError
                    format_price = "{:,.2f}".format(round(price, 2))
                    temp_basket.append(int(price))
                    break
                except ValueError:
                    print("Value error, please enter a number.\n")

            item_category = get_category()
            temp_basket.append(item_category)
            
            print(f"\nDo you wish the item from the category {temp_basket[1]}, for £{format_price}")
            
            while True:
                add_item = str(input("Yes/No: "))
                if add_item.lower() == 'yes':
                    basket.append(temp_basket)
                    item_amount+=1
                    del temp_basket
                    break
                elif add_item.lower() == 'no':
                    del temp_basket
                    break
                else:
                    print("Invalid answer, try again.")

        elif active_shopping.lower() == 'b':
            show_basket()
        elif active_shopping.lower() == 'x':       
            if not basket:
                print("\nNo items are in the basket. Cancelling order.")
                exit()
            else:
                break
        else:
            print("Invalid selection, try again.\n")


def get_points(points_list):
    for item in basket:
        value = int(item[0])
        category = item[1]

        if category == "Computing/Gaming":
            if value > 500:
                points = 2000 + ((value-500) * 2)
            else:
                points = value * 4
        elif category == "Home/Electrical":
            points = value * 4
        else:
            points = value * 3
        
        points_list.append(points)
    points_earned = sum(points_list)
    return points_earned
        

def main():
    points_list = []
    total_value = 0
    card_num = loyalty_card_check()
    platform = get_platform()
    shopping()
    
    points_earned = get_points(points_list)
    for item in basket:
        price = item[0]
        total_value += price
    
    if platform == "in-store":
        bonus_points = int(total_value) * 2
    else:
        bonus_points = 0

    final_points = points_earned + bonus_points

    print("-" * 60)
    print(f"Transaction summary of customer: {card_num}")
    print("-" * 60)
    print(f"Total transaction value: £{total_value:,.2f}")
    print("Points earned:")
    
    for i in range(len(points_list)):
        print(f"For item {i+1}: You earned {points_list[i]} points,")

    print("-" * 60)
    print(f"Points subtotal: {final_points}")
    print(f"Bonus points earned: {bonus_points}")
    print("-" * 60)
    print(f"Final total points: {final_points}")
    print("-" * 60)
    
    with open("RetailX_Customer_Rewards_Program.txt", "a") as rewards_sales:
        rewards_sales.write("-" * 60)
        rewards_sales.write(f"\nTransaction summary of customer: {card_num}\n")
        rewards_sales.write("-" * 60)
        rewards_sales.write(f"\nTotal transaction value: £{total_value:,.2f}\n")
        rewards_sales.write("\nPoints earned:\n")
        
        for i in range(len(points_list)):
            rewards_sales.write(f"For item {i+1}: You earned {points_list[i]} points,\n")
        
        rewards_sales.write("-" * 60)
        rewards_sales.write(f"\nPoints subtotal: {final_points}\n")
        rewards_sales.write(f"Bonus points earned: {bonus_points}\n")
        rewards_sales.write("-" * 60)
        rewards_sales.write(f"\nFinal total points: {final_points}\n")
        rewards_sales.write("-\n" * 60)
        rewards_sales.write("#\n"* 60)


main()
