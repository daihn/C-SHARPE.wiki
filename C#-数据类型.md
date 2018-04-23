C# 数据类型

在 C# 中，变量分为以下几种类型：

    值类型（Value types）
    引用类型（Reference types）
    指针类型（Pointer types）
详细的类型见：http://www.runoob.com/csharp/csharp-data-types.html  
挑几个说一下：byte是无符号的。（0\~255）  
            sbyte是有符号的。(-128\~127)

demo1
<pre>
using System;

namespace hello
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("int size: {0}", sizeof(decimal));
            Console.ReadKey();
        }
    };
}
</pre>

引用类型（Reference types）

引用类型不包含存储在变量中的实际数据，但它们包含对变量的引用。

换句话说，它们指的是一个内存位置。使用多个变量时，引用类型可以指向一个内存位置。如果内存位置的数据是由一个变量改变的，其他变量会自动反映这种值的变化。内置的 引用类型有：object、dynamic 和 string。


