命名空间的设计目的是提供一种让一组名称与其他名称分隔开的方式。在一个命名空间中声明的类的名称与另一个命名空间中声明的相同的类的名称不冲突。

demo  
<pre>
using System;

namespace world
{
    class A
    {
        public static int a;
    }
    class B
    {
        public void fun()
        {
            A.a++;
        }
    }
}


namespace hello
{
    class A
    {
        public static int a;
    }
    class B
    {
        public void fun()
        {
            A.a++;
        }
    }

    class Program
    {
        public static void Main(string[] args)
        {
            hello.A.a = 10;
            world.A.a = 100;

            hello.B cls1 = new hello.B();
            cls1.fun();

            world.B cls2 = new world.B();
            cls2.fun();

            Console.WriteLine(hello.A.a);
            Console.WriteLine(world.A.a);

            Console.ReadKey();
        }
    }
}
</pre>