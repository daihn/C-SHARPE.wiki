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

- 按输出传递参数
return 语句可用于只从函数中返回一个值。但是，可以使用 输出参数 来从函数中返回两个值。输出参数会把方法输出的数据赋给自己，其他方面与引用参数相似。
<pre>
using System;

namespace hello
{
    class Program
    {
        /// <summary>
        ///  C#的参数传出out，RP
        /// </summary>
        /// <param name="a"></param>
        /// <param name="b"></param>
        public static void swap(out int a)
        {
            a = 10;
        }


        public static void Main(string[] args)
        {
            int a = 100;
            Console.WriteLine("a is {0}", a);


            swap(out a);

            Console.WriteLine("a is {0}", a);
            Console.ReadKey();
        }
   
    };
}
</pre>



- 局部变量是只能在函数内部访问到的，而字段可以在整个类中访问到,在外部声明可以在其他方法使用的时候进行调用，比如有另外一个方法想要调用max值即可直接使用；