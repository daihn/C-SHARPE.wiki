C# 单问号 ? 与 双问号 ??

? : 单问号用于对 int,double,bool 等无法直接赋值为 null 的数据类型进行 null 的赋值，意思是这个数据类型是 NullAble 类型的。
?? : 双问号 可用于判断一个变量在为 null 时返回一个指定的值。

C# 提供了一个特殊的数据类型，nullable 类型（可空类型），可空类型可以表示其基础值类型正常范围内的值，再加上一个 null 值。

<pre>
using System;

namespace hello
{
    class Program
    {
        public static void Main(string[] args)
        {
            int? a;

            // a 为可空类型，可以赋值为null
            a = null;
            Console.WriteLine("a is {0}", a);


            int b = 10;

            // NULL合并运算符，a为NULL则 c = b，否则等于a
            int c = a ?? b;

            Console.WriteLine(c);

            Console.WriteLine();
            Console.ReadKey();
        }
   
    };
}
</pre>