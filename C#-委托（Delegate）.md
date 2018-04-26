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

- 委托的多播（Multicasting of a Delegate）

委托对象可使用 "+" 运算符进行合并。一个合并委托调用它所合并的两个委托。只有相同类型的委托可被合并。"-" 运算符可用于从合并的委托中移除组件委托。

使用委托的这个有用的特点，您可以创建一个委托被调用时要调用的方法的调用列表。这被称为委托的 多播（multicasting），也叫组播。
<pre>
using System;

delegate int MulDelegateTest(int n);
class NumberChanger
{
    public static int num = 10;

    public static int AddNumber(int n)
    {
        return num += n;
    }
    public static int MulNumber(int n)
    {
        return num *= n;
    }

    public static void Main(string[] args)
    {
        MulDelegateTest mg;
        MulDelegateTest mg1 = new MulDelegateTest(AddNumber);
        MulDelegateTest mg2 = new MulDelegateTest(MulNumber);
        mg = mg1;
        mg += mg2;

        mg(15);        // ((10 + 15) * 15) = 375 

        Console.WriteLine(NumberChanger.num);
        Console.ReadKey();
    }

}
</pre>


委托（Delegate）的用途

下面的实例演示了委托的用法。委托 printString 可用于引用带有一个字符串作为输入的方法，并不返回任何东西。

我们使用这个委托来调用两个方法，第一个把字符串打印到控制台，第二个把字符串打印到文件：

<pre>
using System;
using System.IO;

namespace DelegateAppl
{
   class PrintString
   {
      static FileStream fs;
      static StreamWriter sw;
      // 委托声明
      public delegate void printString(string s);

      // 该方法打印到控制台
      public static void WriteToScreen(string str)
      {
         Console.WriteLine("The String is: {0}", str);
      }
      // 该方法打印到文件
      public static void WriteToFile(string s)
      {
         fs = new FileStream("c:\\message.txt",
         FileMode.Append, FileAccess.Write);
         sw = new StreamWriter(fs);
         sw.WriteLine(s);
         sw.Flush();
         sw.Close();
         fs.Close();
      }
      // 该方法把委托作为参数，并使用它调用方法
      public static void sendString(printString ps)
      {
         ps("Hello World");
      }
      static void Main(string[] args)
      {
         printString ps1 = new printString(WriteToScreen);
         printString ps2 = new printString(WriteToFile);
         sendString(ps1);
         sendString(ps2);
         Console.ReadKey();
      }
   }
}
</pre>