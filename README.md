# C-Program-for-finding-the-factorial-of-long-number
C Program for finding the factorial for bigger digit like greater than 12, kyunki c program me hum nomally maximum 20 tak ka hi factorial nikal sakte hain 
#include<stdio.h>
//Function Definition
unsigned long long factorial(int n)
{
    int i;
    unsigned long long fact = 1;
    for (i = 1; i <= n; i++)
        {
            fact = fact * i;
        }
    return fact;
}
int main()
{
    int num;
    printf("Enter a number: ");
    scanf("%d", &num);

    printf("factorial = %llu", factorial(num)); //Function Call
    return 0;
}
/* output
Enter a number: 20
factorial = 2432902008176640000
