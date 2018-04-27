启动一个程序，系统在内存中创建一个新进程，进程内部是系统创建的线程，线程可以派生其他线程，这就有了多线程。  
进程内的多个线程共享进程的资源，系统为处理器规划的单元是线程。  

异步编程可以实现在新线程里面运行一部分代码，或改变代码的执行顺序。  
### 什么是异步  

启动程序时，系统会在内存中创建一个新的进程。进程是构成运行程序的资源集合。包括虚地址空间、文件句柄和许多其他程序运行所需的东西。  
在进程内部，系统创建了一个称为线程的内核（kernel）对象，它代表了真正执行的程序。（线程是“执行线程”的简称）一旦进程建立，系统会在Main方法的第一行语句处就开始线程的执行。  

关于线程，需要了解以下知识点：  
- 默认情况下，一个进程只包含一个线程，从程序的开始一直执行到结束
- 线程可以派生其他线程，因此在任意时刻，一个进程都可能包含不同状态的多个线程，来执行程序的不同部分
- 如果一个进程拥有多个线程，它们将共享进程的资源
- 系统为处理器执行所规划的单元是线程，不是进程

本章我们将学习异步编程。在异步程序中，程序代码不需要按照编写的顺序严格执行。有时需要在一个新的线程中运行一部分代码，有时无需创建新的线程，但为了更好地利用单个线程的能力，需要改变代码的执行顺序。  

如果一个程序调用某个方法，等待其执行所有处理后才继续执行，我们就称这样的方法是同步的。这是默认形式，在本章之前你所看到的都是这种形式。
相反，异步的方法在处理完成之前就返回到调用方法。C#的async/await特性可以创建并使用异步方法。该特性由三个部分组成，如下所示。
- 调用方法（calling method）:该方法调用异步方法，然后在异步方法（可能在相同的线程，也可能在不同的线程）执行其任务的时候继续执行
- 异步（async）方法：该方法异步执行其工作，然后立即返回到调用方法
- await表达式：用于异步方法内部，指明需要异步执行的任务。一个异步方法可以包含任意多个await表达式，不过如果一个都不包含的话编译器会发出警告
一个小李子  
<pre>
using System;
using System.Threading;
using System.Threading.Tasks;

class MyClass
{
    public static void PrintA()
    {
        for(int i =0; i < 1000000; i++)
        {
            Console.WriteLine("A");
        }
    }

    public static void PrintB()
    {
        for (int i = 0; i < 1000000; i++)
        {
            Console.WriteLine("B");
        }
    }

    public static async Task RunA()
    {        
        await Task.Run(() => PrintA());
    }

    public static async Task RunB()
    {
        await Task.Run(() => PrintB());
    }

    public static void Main(string[] args)
    {
        Task ta = RunA();
        Task tb = RunB();
        try
        {
            ta.Start();
            tb.Start();

        }
        catch (Exception e)
        {
            Console.WriteLine(e.Message);
        }
        
        Console.WriteLine("Thread is run over");

        Console.ReadLine();
    }
}
</pre>
