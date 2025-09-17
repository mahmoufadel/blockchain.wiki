
## Coding
output : 

`using System;`

`public class Program`
`{`
    `// Recursive function to return nth Fibonacci number`
    `public static int Function(int n)`
    `{`
        `if (n <= 1) `
            `return n;   // Base case: Fib(0) = 0, Fib(1) = 1`
        `return Function(n - 1) + Function(n - 2);`
    `}`

    `public static void Main(string[] args)`
    `{`
        `int n = 10; // Example: print first 10 Fibonacci numbers`

        `Console.WriteLine($"First {n} Fibonacci numbers:");`
        `for (int i = 0; i < n; i++)`
        `{`
            `Console.Write(Function(i) + " ");`
        `}`
    `}`
`}`

Output :

`
public static void Main(string[] args)
{
    int[] array = { 3, 0, 2, 5, -1, 4, 1 };
    int t;

    foreach (int item in array)
        Console.Write(item + " ");
    Console.Write("\n");

    for (int p = 0; p <= array.Length - 2; p++)
    {
        for (int i = 0; i <= array.Length - 2; i++)
        {
            if (array[i] > array[i + 1])
            {
                t = array[i + 1];
                array[i + 1] = array[i];
                array[i] = t;
            }
        }
    }

    Console.WriteLine("New array :");
    foreach (int aa in array)
        Console.Write(aa + " ");
    Console.Write("\n");
}

`