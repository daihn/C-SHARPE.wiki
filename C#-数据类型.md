C# 数据类型

在 C# 中，变量分为以下几种类型：

    值类型（Value types）
    引用类型（Reference types）
    指针类型（Pointer types）
详细的类型见：http://www.runoob.com/csharp/csharp-data-types.html  
挑几个说一下：
- byte是无符号的。（0\~255）  
- sbyte是有符号的。(-128\~127)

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

### 对象（Object）类型

对象（Object）类型 是 C# 通用类型系统（Common Type System - CTS）中所有数据类型的终极基类。Object 是 System.Object 类的别名。所以对象（Object）类型可以被分配任何其他类型（值类型、引用类型、预定义类型或用户自定义类型）的值。但是，在分配值之前，需要先进行类型转换。

当一个值类型转换为对象类型时，则被称为 装箱；另一方面，当一个对象类型转换为值类型时，则被称为 拆箱。  
demo2
<pre>
using System;

namespace hello
{
    class Program
    {
        static void Main(string[] args)
        {
            object obj;
            obj = 100;
            int a = (int)obj;

            Console.WriteLine("a : {0}", a);
            Console.ReadKey();
        }
    };
}
</pre>

### 动态（Dynamic）类型

您可以存储任何类型的值在动态数据类型变量中。这些变量的类型检查是在运行时发生的。

声明动态类型的语法：

dynamic < variable_name > = value;

demo3  
<pre>
using System;

namespace hello
{
    class Program
    {
        static void Main(string[] args)
        {
            dynamic d = 20;
        }
    };
}
</pre>

- 以上两点类似于c中的void *  

### 字符串（String）类型

字符串（String）类型 允许您给变量分配任何字符串值。字符串（String）类型是 System.String 类的别名。它是从对象（Object）类型派生的。字符串（String）类型的值可以通过两种形式进行分配：引号和 @引号  
C# string 字符串的前面可以加 @（称作"逐字字符串"）将转义字符（\）当作普通字符对待  

demo4  
<pre>
using System;

namespace hello
{
    class Program
    {
        static void Main(string[] args)
        {
            string path1 = @"C:\Program Files";
            string path2 = "C:\\Program Files";

            Console.WriteLine("path1\t:{0}", path1);
            Console.WriteLine("path2\t:{0}", path2);

            Console.ReadKey();
        }
    };
}
</pre>
### 指针类型（Pointer types）
指针类型变量存储另一种类型的内存地址。C# 中的指针与 C 或 C++ 中的指针有相同的功能。

demo5（char*和string之间的转换）
<pre>
using System;

namespace hello
{
    class Program
    {
        static void Main(string[] args)
        {
            string str = "abcd256我哈   weef是的";
            char[] ch = str.ToCharArray();

            for (int i = 0; i < str.Length; i++)
            {
                Console.Write("{0}",ch[i]);
            }
            Console.WriteLine();
            Console.ReadKey();
        }
    };
}
</pre>




