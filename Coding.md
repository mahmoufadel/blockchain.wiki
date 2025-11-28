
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
4. LinqExercise :: How many times IsEven/DoNothing fns called ?

```
void LinqExercise()
    {
        List<int> numbers = new List<int> {8, 2, 3, 4, 5, 6 };

        var result = numbers
            .Where(IsEven)         
            .Select(DoNothing)           
            .Take(2); 

        Console.WriteLine("Final Result: " + string.Join(", ", result));
    }

     bool IsEven(int n)
    {
        Console.WriteLine($"IsEven executed for {n}");
        return n % 2 == 0;
    }

     int DoNothing(int n)
    {
        Console.WriteLine($"nothing executed for {n}");
        return n ;
    }

```

5. Given an array of integers, find the integer that has the highest odd repetition count. 
" Take the following array as an example. What is the expected output? 
[4,1,2,3,4,3,2,3,2,3] 
```
public static int GetHighestOddRepeatedCount(int[] numbers)
{
    Dictionary<int, int> counts = new Dictionary<int, int>();
   
    foreach (var n in numbers)
    {
        if (!counts.ContainsKey(n))
            counts[n] = 1;
        else
            counts[n]++;
    }

    int highestOddCount = 0;    
    foreach (var pair in counts)
    {
        int count = pair.Value;
        if (count % 2 != 0 && count > highestOddCount)
        {
            highestOddCount = count;
        }
    }
    return highestOddCount; 
}


```
