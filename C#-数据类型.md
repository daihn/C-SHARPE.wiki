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