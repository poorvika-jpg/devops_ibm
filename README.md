# devops_ibm
#include <stdio.h>

int main() {
    int a, b, sum;

    // Prompt user for input
    printf("Enter two integers: ");
    scanf("%d %d", &a, &b);

    // Add the two numbers
    sum = a + b;

    // Display the result
    printf("%d + %d = %d\n", a, b, sum);

    return 0;
}
