# Tell me out for this code 
`public static void Main(string[] args)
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
}`