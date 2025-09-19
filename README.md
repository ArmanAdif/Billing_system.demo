#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define maxitem 100
#define maxitemlength 100

struct Item {
    int id;
    char name[maxitemlength];
    float price;
    int quantity;
};

struct Item items[maxitem];
int itemCount = 0;

void addItem() {
    if (itemCount >= maxitem) {
        printf("Cannot add more items. The inventory is full.\n");
        return;
    }
    struct Item newItem;
    printf("Enter item ID: ");
    scanf("%d", &newItem.id);
    printf("Enter item name: ");
    getchar();
    fgets(newItem.name, maxitemlength, stdin);
    newItem.name[strcspn(newItem.name, "\n")] = 0;
    printf("Enter item price: ");
    scanf("%f", &newItem.price);
    printf("Enter item quantity: ");
    scanf("%d", &newItem.quantity);
    items[itemCount++] = newItem;
    printf("Item added successfully!\n");
}

void displayItems() {
    if (itemCount == 0) {
        printf("No items to display.\n");
        return;
    }
    printf("ID\tName\t\tPrice\tQuantity\n");
    printf("-------------------------------------------------\n");
    for (int i = 0; i < itemCount; i++) {
        printf("%d\t%s\t\t%.2f\t%d\n", items[i].id, items[i].name, items[i].price, items[i].quantity);
    }
}

void generateBill() {
    int id, quantity;
    float total = 0.0;
    printf("Enter item IDs and quantities (enter -1 to end):\n");
    while (1) {
        printf("Enter item ID: ");
        scanf("%d", &id);
        if (id == -1)
            break;
        printf("Enter quantity: ");
        scanf("%d", &quantity);
        int found = 0;
        for (int i = 0; i < itemCount; i++) {
            if (items[i].id == id) {
                if (items[i].quantity < quantity) {
                    printf("Not enough stock for item %s. Available quantity: %d\n", items[i].name, items[i].quantity);
                } else {
                    printf("Item: %s, Price: %.2f, Quantity: %d, Total: %.2f\n",
                           items[i].name, items[i].price, quantity, items[i].price * quantity);
                    total += items[i].price * quantity;
                    items[i].quantity -= quantity;
                    found = 1;
                }
                break;
            }
        }
        if (!found) {
            printf("Item with ID %d not found.\n", id);
        }
    }
    printf("Total bill amount: %.2f\n", total);
}

void sortItemsByPrice() {
    if (itemCount == 0) {
        printf("No items to sort.\n");
        return;
    }
    struct Item temp;
    for (int i = 0; i < itemCount - 1; i++) {
        for (int j = i + 1; j < itemCount; j++) {
            if (items[i].price > items[j].price) {
                temp = items[i];
                items[i] = items[j];
                items[j] = temp;
            }
        }
    }
    printf("Items sorted by price successfully!\n");
    displayItems();
}

void checkLowStock() {
    int threshold;
    printf("Enter low stock threshold: ");
    scanf("%d", &threshold);
    int found = 0;

    printf("Items with stock below %d:\n", threshold);
    printf("ID\tName\t\tPrice\tQuantity\n");
    printf("-------------------------------------------------\n");
    for (int i = 0; i < itemCount; i++) {
        if (items[i].quantity < threshold) {
            printf("%d\t%s\t\t%.2f\t%d\n", items[i].id, items[i].name, items[i].price, items[i].quantity);
            found = 1;
        }
    }

    if (!found) {
        printf("No items are below the threshold.\n");
    }
}

int main() {
    int choice;
    while (1) {
        printf("\nBilling System\n");
        printf("1. Add Item\n");
        printf("2. Display Items\n");
        printf("3. Generate Bill\n");
        printf("4. Sort Items by Price\n");
        printf("5. Check Low Stock\n");
        printf("6. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                addItem();
                break;
            case 2:
                displayItems();
                break;
            case 3:
                generateBill();
                break;
            case 4:
                sortItemsByPrice();
                break;
            case 5:
                checkLowStock();
                break;
            case 6:
                exit(0);
            default:
                printf("Invalid choice. Please try again.\n");
        }
    }
    return 0;
}

