### C# 方法  
一个方法是把一些相关的语句组织在一起，用来执行一个任务的语句块。每一个 C# 程序至少有一个带有 Main 方法的类。  

递归调用：
<pre>
using System;

namespace hello
{
    class Program
    {
       
        public class A
        {
            
            public int recursion(int n)
            {
                if (n == 1 || n == 2)
                {
                    return 1;
                }
                return recursion(n - 1) + recursion(n -2);
            }
        };

        public static void Main(string[] args)
        {
            A func = new A();

            int sum = func.recursion(10);
            Console.WriteLine(sum);
            Console.ReadKey();
        }
    };
}
</pre>

按值传递参数
按引用传递参数

demo
<pre>
using System;

namespace hello
{
    class Program
    {
        /// <summary>
        ///  C#的引用用ref，RP
        /// </summary>
        /// <param name="a"></param>
        /// <param name="b"></param>
        public static void swap(ref int a,ref int b)
        {
            int temp = a;
            a = b;
            b = temp;
        }


        public static void Main(string[] args)
        {
            int a = 100;
            int b = 200;

            Console.WriteLine("a is {0},b is {1}", a, b);
            swap(ref a,ref b);

            Console.WriteLine("a is {0},b is {1}", a, b);
            Console.ReadKey();
        }
   
    };
}
</pre>