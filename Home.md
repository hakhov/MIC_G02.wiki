Welcome to the MIC_G02 wiki!
using System;

namespace ConsoleApp88
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Printtext("Genereted Vector", ConsoleColor.Red);

            int[] arr = GenerateVectorAutomaticly(5);
            PrintVector(arr);
            Printtext("Is Prime Elements", ConsoleColor.Yellow);


            for (int i = 0; i < arr.Length; i++)
            {
                if (GetPrime(arr[i]))
                {
                    Printtext(arr[i].ToString(), ConsoleColor.Green);
                }

            }
        }

        private static bool GetPrime(int number)
        {
            for (int i = 2; i < Math.Sqrt(number); i++)
            {
                if (number % i == 0) return false;
            }

            return true;
        }

        //private static int GetPrime(int number)
        //{
        //    bool t = true;
        //    for (int i = 2; i < Math.Sqrt(number); i++)
        //    {
        //        if (number % i == 0) t = false;
        //    }

        //    if (t)
        //        return number;
        //    else
        //        return -1;
        //}

        private static void PrintVector(int[] arr)
        {
            for (int i = 0; i < arr.Length; i++)
            {
                Console.Write(arr[i] + "\t");
            }
            Console.WriteLine();
        }

        private static int[] GenerateVectorAutomaticly(int count)
        {
            int[] arr = new int[count];
            for (int i = 0; i < count; i++)
            {
                arr[i] = new Random().Next(-20, 20);
            }
            return arr;
        }

        private static void Printtext(string text, ConsoleColor color)
        {
            Console.ForegroundColor = color;
            Console.WriteLine(text);
            Console.ResetColor();
            Console.WriteLine();
        }
    }
}
