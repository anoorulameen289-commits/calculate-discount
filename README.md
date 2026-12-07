# calculate-discount
This program reads the purchase amount from the user. If the purchase amount is ₹1000 or more, it calculates a 10% discount. It then calculates the final bill amount after deducting the discount and displays the original amount, discount amount, and final bill amount.
#include <stdio.h>

int main()
{
    int purchase_amount, discount_amount = 0, final_bill;

    printf("Enter purchase amount: ");
    scanf("%d", &purchase_amount);

    if (purchase_amount >= 1000)
    {
        discount_amount = purchase_amount * 10 / 100;
    }

    final_bill = purchase_amount - discount_amount;

    printf("Original Amount : %d\n", purchase_amount);
    printf("Discount Amount : %d\n", discount_amount);
    printf("Final Bill Amount : %d\n", final_bill);

    return 0;
}
