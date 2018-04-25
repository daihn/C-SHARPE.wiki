多态性意味着有多重形式。在面向对象编程范式中，多态性往往表现为"一个接口，多个功能"。
多态性可以是静态的或动态的。在静态多态性中，函数的响应是在编译时发生的。在动态多态性中，函数的响应是在运行时发生的。  

静态多态性
在编译时，函数和对象的连接机制被称为早期绑定，也被称为静态绑定。  
C# 提供了两种技术来实现静态多态性。分别为：函数重载，运算符重载  

demo：函数重载
<pre>
using System;

namespace hello
{
    class Program
    {
        public void print(int i)
        {
            Console.WriteLine(i);
        }

        public void print(string str)
        {
            Console.WriteLine(str);
        }

        public void print(bool b)
        {
            Console.WriteLine(b);
        }

        public static void Main(string[] args)
        {
            Program p = new Program();

            p.print(10);
            p.print("fuck");
            p.print(true);

            Console.ReadKey();
        }
    }
}
</pre>


