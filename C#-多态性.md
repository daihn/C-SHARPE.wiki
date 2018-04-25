多态性意味着有多重形式。在面向对象编程范式中，多态性往往表现为"一个接口，多个功能"。
多态性可以是静态的或动态的。在静态多态性中，函数的响应是在编译时发生的。在动态多态性中，函数的响应是在运行时发生的。  

- 静态多态性
在编译时，函数和对象的连接机制被称为早期绑定，也被称为静态绑定。  
C# 提供了两种技术来实现静态多态性。分别为：函数重载，运算符重载  

demo：函数重载
<pre>
using System;

namespace hello
{
    class Program
    {
        public void print(int i)
        {
            Console.WriteLine(i);
        }

        public void print(string str)
        {
            Console.WriteLine(str);
        }

        public void print(bool b)
        {
            Console.WriteLine(b);
        }

        public static void Main(string[] args)
        {
            Program p = new Program();

            p.print(10);
            p.print("fuck");
            p.print(true);

            Console.ReadKey();
        }
    }
}
</pre>

- 动态多态性

C# 允许您使用关键字 abstract 创建抽象类，用于提供接口的部分类的实现。当一个派生类继承自该抽象类时，实现即完成。抽象类包含抽象方法，抽象方法可被派生类实现。派生类具有更专业的功能。

请注意，下面是有关抽象类的一些规则：
    您不能创建一个抽象类的实例。  
    您不能在一个抽象类外部声明一个抽象方法。  
    通过在类定义前面放置关键字 sealed，可以将类声明为密封类。当一个类被声明为 sealed 时，它不能被继承。抽象类不能被声明为 sealed。  

<pre>
using System;

namespace hello
{
    class Program
    {
        public static void Main(string[] args)
        {
            Rectangle rc = new Rectangle(14);
            int area = rc.GetArea();

            Console.WriteLine(area);
            Console.ReadKey();
        }
    }
    abstract class Shape
    {
        public abstract int GetArea();
    }

    class Rectangle : Shape
    {
        public Rectangle(int a=10, int b=10)
        {
            width = a;
            length = b;
        }

        public int width;
        public int length;

        public override int GetArea()
        {
            return width * length;
        }
    }
}
</pre>

当有一个定义在类中的函数需要在继承类中实现时，可以使用虚方法。虚方法是使用关键字 virtual 声明的。虚方法可以在不同的继承类中有不同的实现。对虚方法的调用是在运行时发生的。

动态多态性是通过 抽象类 和 虚方法 实现的。

demo  
<pre>
using System;

namespace hello
{

    class Father
    {
        public virtual void print()
        {
            Console.WriteLine("I'father");
        }

        public void fuck()
        {
            Console.WriteLine("you must use it");
        }
    }

    class Son : Father
    {
        public override void print()
        {
            Console.WriteLine("I'm son");
        }

        public void fuck()
        {
            Console.WriteLine("fuck");
        }
    }
    class Program
    {
        public static void Main(string[] args)
        {
            // 这种情况是一样效果的
            Son son = new Son();
            son.print();
            son.fuck();

            // 这种情况的时候virtual似乎才有那么点用，override
            Father father = new Son();
            father.print();
            father.fuck();

            Console.ReadKey();
        }
    }
}
</pre>
