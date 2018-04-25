C# 结构体（Struct）
在 C# 中，结构体是值类型数据结构。它使得一个单一变量可以存储各种数据类型的相关数据。struct 关键字用于创建结构体。  
demo  
<pre>
using System;



namespace hello
{
    struct Student
    {
        private string name;
        private int age;
        private bool sex;    // true is boy,and false is girl 

        public void setInfo(string _name, int _age, bool _sex)
        {
            name = _name;
            age = _age;
            sex = _sex;
        }

        public void display()
        {
            Console.WriteLine("Name:{0}",name);
            Console.WriteLine("Age:{0}",age);
            Console.WriteLine("Sex:{0}",sex);
            Console.WriteLine();
        }
    };

    class Program
    {
        // struct

        public static void Main(string[] args)
        {
            Student li = new Student();
            Student han = new Student();

            li.setInfo("LiLei", 18, true);
            han.setInfo("Hanmeimei", 17, false);

            li.display();
            han.display();
 
            Console.ReadKey();
        }
    };
}
</pre>

补充：类与结构体的区别

- 1、结构体中声明的字段无法赋予初值，类可以。

- 2、结构体的构造函数中，必须为结构体所有字段赋值，类的构造函数无此限制:
首先明确，类的对象是存储在堆空间中，结构存储在栈中。堆空间大，但访问速度较慢，栈空间小，访问速度相对更快。故而，当我们描述一个轻量级对象的时候，结构可提高效率，成本更低。当然，这也得从需求出发，假如我们在传值的时候希望传递的是对象的引用地址而不是对象的拷贝，就应该使用类了。


