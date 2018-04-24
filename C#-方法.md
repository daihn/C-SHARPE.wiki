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