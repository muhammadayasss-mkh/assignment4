using System;

class AlphabetPyramid
{
    static void Main()
    {
        int n = 4;

        for (int i = 1; i <= n; i++)
        {
            char ch = 'A';

            // Increasing part
            for (int j = 1; j <= i; j++)
            {
                Console.Write(ch);
                ch++;
            }

            ch -= 2;

            // Decreasing part
            for (int j = 1; j < i; j++)
            {
                Console.Write(ch);
                ch--;
            }

            Console.WriteLine();
        }
    }
}


using System;

class NumberPalindrome
{
    static void Main()
    {
        int n = 5;

        for (int i = 1; i <= n; i++)
        {
            // Increasing numbers
            for (int j = 1; j <= i; j++)
            {
                Console.Write(j);
            }

            // Decreasing numbers
            for (int j = i - 1; j >= 1; j--)
            {
                Console.Write(j);
            }

            Console.WriteLine();
        }
