C# 中的委托（Delegate）类似于 C 或 C++ 中函数的指针。委托（Delegate） 是存有对某个方法的引用的一种引用类型变量。引用可在运行时被改变。
委托（Delegate）特别用于实现事件和回调方法。所有的委托（Delegate）都派生自 System.Delegate 类。

函数指针类似。
<pre>
using System;


delegate int NumberChanger(int n);
class TestDelegate
{
    public static int num = 10;

    public static int AddNumber(int n)
    {
        return num = n + num;
    }

    public static int MulNumber(int n)
    {
        return num = n * num;
    }

    public static void Main(string[] args)
    {
        NumberChanger nc1 = new NumberChanger(AddNumber);
        NumberChanger nc2 = new NumberChanger(MulNumber);

        nc1(5);         // 5 + 10
        Console.WriteLine(TestDelegate.num);

        nc2(10);        // 10 * 15
        Console.WriteLine(TestDelegate.num);

        Console.ReadKey();
    }
}

</pre>