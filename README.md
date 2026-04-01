#include<stdio.h>
int addNumbers(int a, int b) {
    return a + b;
}

int main() {
    int num1, num2, sum;

    
    printf("Enter two integers: ");
    scanf("%d %d", &num1, &num2);

    
    sum = addNumbers(num1, num2);

    
    printf("Sum: %d\n", sum);

    return 0;
}
