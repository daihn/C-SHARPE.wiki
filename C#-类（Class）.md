当你定义一个类时，你定义了一个数据类型的蓝图。这实际上并没有定义任何的数据，但它定义了类的名称意味着什么，也就是说，类的对象由什么组成及在这个对象上可执行什么操作。对象是类的实例。构成类的方法和变量成为类的成员。
- 类的默认访问标识符是 internal，成员的默认访问标识符是 private。
- 将类成员函数声明为public static无需实例化即可调用类成员函数
static demo  

<pre>
using System;

namespace hello
{
    class Program
    {
        public static void Main(string[] args)
        {
            int num = AddClass.Add(2,3);

            Console.WriteLine(num);
            Console.ReadKey();
        }
    }

    class AddClass
    {
        public static int Add(int x, int y)
        {
            return x + y;
        }
    }
}
</pre>
