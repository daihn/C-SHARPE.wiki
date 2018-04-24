运算符是一种告诉编译器执行特定的数学或逻辑操作的符号。
C# 有丰富的内置运算符，分类如下：  
    算术运算符，关系运算符，逻辑运算符，位运算符，赋值运算符，其他运算符


其他运算符

下表列出了 C# 支持的其他一些重要的运算符，包括 sizeof、typeof 和 ? :。
运算符	描述	实例
sizeof()	返回数据类型的大小。	sizeof(int)，将返回 4.
typeof()	返回 class 的类型。	typeof(StreamReader);
&	返回变量的地址。	&a; 将得到变量的实际地址。
*	变量的指针。	*a; 将指向一个变量。
? :	条件表达式	如果条件为真 ? 则为 X : 否则为 Y
is	判断对象是否为某一类型。	If( Ford is Car) // 检查 Ford 是否是 Car 类的一个对象。
as	强制转换，即使转换失败也不会抛出异常。	Object obj = new StringReader("Hello");
StringReader r = obj as StringReader;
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
            // typeof()  返回值为类的名称
            Console.WriteLine(typeof(fuck));
            Console.ReadKey();
        }
    };
}
</pre>
- 其他的和c++语法基本一致。