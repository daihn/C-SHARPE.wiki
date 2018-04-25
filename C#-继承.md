继承是面向对象程序设计中最重要的概念之一。继承允许我们根据一个类来定义另一个类，这使得创建和维护应用程序变得更容易。同时也有利于重用代码和节省开发时间。
  
当创建一个类时，程序员不需要完全重新编写新的数据成员和成员函数，只需要设计一个新的类，继承了已有的类的成员即可。这个已有的类被称为的基类，这个新的类被称为派生类。
  
继承的思想实现了 属于（IS-A） 关系。例如，哺乳动物 属于（IS-A） 动物，狗 属于（IS-A） 哺乳动物，因此狗 属于（IS-A） 动物。

一个简单的小李子：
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
            People p = new People();
            p.live();
            p.breah();
            p.run();

            Console.ReadKey();
        }
    }

    class Animal
    {
        protected int age;

        public void live()
        {
            Console.WriteLine("I'm alive");
        }
    }

    class Nurse : Animal
    {
        int pulmonary;

        public void breah()
        {
            Console.WriteLine("I can breah");
        }
    }

    class People : Nurse
    {
        string name;
        string profession;

        public void run()
        {
            Console.WriteLine("I can run");
        }
    }
}
</pre>


- 多继承  
多重继承指的是一个类别可以同时从多于一个父类继承行为与特征的功能。与单一继承相对，单一继承指一个类别只可以继承自一个父类。

**C# 不支持多重继承。但是，您可以使用接口来实现多重继承。**
例子：  
<pre>
using System;

namespace hello
{
    class Program
    {
        public static void Main(string[] args)
        {
            Rectangle rc = new Rectangle();
            rc.setWidth(10);
            rc.setLength(10);
            int area = rc.GetArea();
            Console.WriteLine("area == {0}", area);

            rc.paint();
            Console.ReadKey();
        }
    }

    public class Sharp
    {
        protected int width;
        protected int length;

        public void setWidth(int w)
        {
            width = w;
        }

        public void setLength(int l)
        {
            length = l;
        }
    }

    public interface Paint
    {
        void paint();
    }

    public class Rectangle : Sharp, Paint
    {
        public void paint()
        {
            Console.WriteLine("画个矩形");
        }

        public int GetArea()
        {
            return width * length;
        }
    }
}
</pre>



