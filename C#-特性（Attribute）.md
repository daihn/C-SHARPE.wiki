C# 特性（Attribute）

特性（Attribute）是用于在运行时传递程序中各种元素（比如类、方法、结构、枚举、组件等）的行为信息的声明性标签。您可以通过使用特性向程序添加声明性信息。一个声明性标签是通过放置在它所应用的元素前面的方括号（[ ]）来描述的。

特性（Attribute）用于添加元数据，如编译器指令和注释、描述、方法、类等其他信息。.Net 框架提供了两种类型的特性：预定义特性和自定义特性。

- Conditional  
这个预定义特性标记了一个条件方法，其执行依赖于指定的预处理标识符。  
它会引起方法调用的条件编译，取决于指定的值，比如 Debug 或 Trace。例如，当调试代码时显示变量的值。
<pre>
#define DEBUG
using System;
using System.Diagnostics;

namespace hello
{
    public class Test
    {
        [Conditional("DEBUG")]
        public static void Message(string str)
        {
            Console.WriteLine(str);
        }

        public static void function1(string str)
        {
            Message(str);
            function2("In the Function2");
        }

        public static void function2(string str)
        {
            Message(str);
        }

        public static void Main(string[] args)
        {
            Message("In the Main function");
            function1("In the Function1");
            Console.ReadKey();
        }
    }
}

</pre>  

- Obsolete
这个预定义特性标记了不应被使用的程序实体。它可以让您通知编译器丢弃某个特定的目标元素。例如，当一个新方法被用在一个类中，但是您仍然想要保持类中的旧方法，您可以通过显示一个应该使用新方法，而不是旧方法的消息，来把它标记为 obsolete（过时的）。  

obsolete 表示该函数被弃用掉了  
<pre>
using System;

public class Test
{
    [Obsolete("Don't use the old function",true)]
    public static void OldMessage()
    {
        Console.WriteLine("Old Message is called");
    }

    public static void NewMessage()
    {
        Console.WriteLine("New Message is called");
    }

    public static void Main(string[] args)
    {
        NewMessage();
        Console.ReadKey();
    }
}
</pre>

- 创建自定义特性（Attribute）