#include <stdio.h>

int main(void) {
    int choice;
    float temp, result;

    printf("1. Celsius to Fahrenheit\n");
    printf("2. Fahrenheit to Celsius\n");
    printf("Enter choice: ");
    scanf("%d", &choice);

    if (choice == 1) {
        printf("Enter temperature in C: ");
        scanf("%f", &temp);
        result = (temp * 9 / 5) + 32;
        printf("%.2f C = %.2f F\n", temp, result);
    } else if (choice == 2) {
        printf("Enter temperature in F: ");
        scanf("%f", &temp);
        result = (temp - 32) * 5 / 9;
        printf("%.2f F = %.2f C\n", temp, result);
    } else {
        printf("Invalid choice!\n");
    }
    return 0;
}
