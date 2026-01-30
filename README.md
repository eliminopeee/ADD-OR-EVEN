#include <stdio.h>

int main() {
    int number;

    printf("Even and Odd Number Checker\n");
    printf("Enter a number: ");
    scanf("%d", &number);

    if (number % 2 == 0) {
        printf("%d is an Even number\n", number);
    } else {
        printf("%d is an Odd number\n", number);
    }

    return 0;
}
