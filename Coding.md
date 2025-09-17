
## Coding
1.  
```

using System;

public class Program
{    
    public static int Function(int n)
    {
        if (n <= 1) 
            return n;  
        return Function(n - 1) + Function(n - 2);
    }

    public static void Main(string[] args)
    {
        int n = 10;        
        for (int i = 0; i < n; i++)
        {
            Console.Write(Function(i) + " ");
        }
    }
}
 ```

2.Output :

```
  using System;

public class Program
{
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
}

```

3.Where 
```
using System;
using System.Collections.Generic;

public static class MyLinq
{
    // Extension method for IEnumerable<T>
    public static IEnumerable<T> Where<T>(this IEnumerable<T> source, Func<T, bool> predicate)
    {
        if (source == null) throw new ArgumentNullException(nameof(source));
        if (predicate == null) throw new ArgumentNullException(nameof(predicate));

        return WhereIterator(source, predicate);
    }

    // Iterator method for deferred execution
    private static IEnumerable<T> WhereIterator<T>(IEnumerable<T> source, Func<T, bool> predicate)
    {
        foreach (T item in source)
        {
            if (predicate(item))
            {
                yield return item; // deferred execution
            }
        }
    }
}
```
