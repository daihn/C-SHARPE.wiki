枚举是一组命名整型常量。枚举类型是使用 enum 关键字声明的。  
C# 枚举是值类型。换句话说，枚举包含自己的值，且不能继承或传递继承  
说明：  
- 枚举列表中的每个符号代表一个整数值，一个比它前面的符号大的整数值。默认情况下，第一个枚举符号的值是 0。
- 第 n 个符号值与第 n-1 个有关。   
- 枚举体在给数组中具体标号位置给予含义是使用，可以使程序更容易读懂和修改。
- 位标志枚举（flags enumeration）
现实中不总是用离散值枚举，以一周中的7天为例，假设要求应用程序用户指定一周中各天的任意组合，便可以使用"位标志枚举"。使用位标志枚举时，可以用或运算创建新的组合值。以星期为例，声明方法如下：  
<pre>
[Flags]
public enum Days
{
    None = 0,
    Sunday = 0x01,          //0000 0001
    Monday = 0x02,          //0000 0010
    Tuesday = 0x04,         //0000 0100
    Wednesday = 0x08,       //0000 1000
    Thursday = 0x10,        //0001 0000
    Friday = 0x20,          //0010 0000
    Saturday = 0x40,        //0100 0000
    Weekend = Sunday | Saturday,     //0100 0001
    Workdays = Monday | Tuesday | Wednesday | Tuesday | Friday, //0011 1110
}
</pre>


demo  
<pre>
using System;

public enum Days
{
    Monday,
    Thesday,
    Wednesday,
    Thuresday,
    Friday,
    Saturday,
    Sunday,
}


namespace hello
{
    class Program
    {
        public static void Main(string[] args)
        {
            Days day = Days.Wednesday;

            Console.WriteLine(day);

            Console.ReadKey();
        }
    };
}
</pre>