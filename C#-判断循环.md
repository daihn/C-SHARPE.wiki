### C# 判断
判断结构要求程序员指定一个或多个要评估或测试的条件，以及条件为真时要执行的语句（必需的）和条件为假时要执行的语句（可选的）。  
- if 语句	        :grinning: 一个 if 语句 由一个布尔表达式后跟一个或多个语句组成。
- if...else 语句	        :grinning:一个 if 语句 后可跟一个可选的 else 语句，else 语句在布尔表达式为假时执行。
- 嵌套 if 语句	        :grinning:您可以在一个 if 或 else if 语句内使用另一个 if 或 else if 语句。
- switch 语句	        :grinning:一个 switch 语句允许测试一个变量等于多个值时的情况。
- 嵌套 switch 语句	:grinning:您可以在一个 switch 语句内使用另一个 switch 语句。
- ? : 运算符             

### C# 循环
有的时候，可能需要多次执行同一块代码。一般情况下，语句是顺序执行的：函数中的第一个语句先执行，接着是第二个语句，依此类推。

- while 循环	        :smiley: 当给定条件为真时，重复语句或语句组。它会在执行循环主体之前测试条件。
- for/foreach 循环	:smiley: 多次执行一个语句序列，简化管理循环变量的代码。
- do...while 循环	:smiley: 除了它是在循环主体结尾测试条件外，其他与 while 语句类似。
- 嵌套循环	        :smiley: 您可以在 while、for 或 do..while 循环内使用一个或多个循环。
- break 语句	        :smiley: 终止 loop 或 switch 语句，程序流将继续执行紧接着 loop 或 switch 的下一条语句。
- continue 语句	        :smiley: 引起循环跳过主体的剩余部分，立即重新开始测试条件。


demo  
<pre>
using System;

namespace hello
{

    class fuck
    { 
    }

    class Program
    {
        public static void Main(string[] args)
        {
            int[] array = new int[10];

            for(int i = 1; i < 10; i++)
            {
                array[i] = i + 10;
            }

            // foreach 用法
            foreach(decimal i in array )
            {
                Console.Write(i);
                Console.Write("\t");
            }

            Console.WriteLine();


            Console.ReadKey();
        }
    };
}
</pre>


