### C# 方法  
一个方法是把一些相关的语句组织在一起，用来执行一个任务的语句块。每一个 C# 程序至少有一个带有 Main 方法的类。  

递归调用：
<pre>
using System;

namespace hello
{
    class Program
    {
       
        public class A
        {
            
            public int recursion(int n)
            {
                if (n == 1 || n == 2)
                {
                    return 1;
                }
                return recursion(n - 1) + recursion(n -2);
            }
        };

        public static void Main(string[] args)
        {
            A func = new A();

            int sum = func.recursion(10);
            Console.WriteLine(sum);
            Console.ReadKey();
        }
    };
}
</pre>

按值传递参数
按引用传递参数

demo
<pre>
using System;

namespace hello
{
    class Program
    {
        /// <summary>
        ///  C#的引用用ref，RP
        /// </summary>
        /// <param name="a"></param>
        /// <param name="b"></param>
        public static void swap(ref int a,ref int b)
        {
            int temp = a;
            a = b;
            b = temp;
        }


        public static void Main(string[] args)
        {
            int a = 100;
            int b = 200;

            Console.WriteLine("a is {0},b is {1}", a, b);
            swap(ref a,ref b);

            Console.WriteLine("a is {0},b is {1}", a, b);
            Console.ReadKey();
        }
   
    };
}
</pre>

- 按输出传递参数
return 语句可用于只从函数中返回一个值。但是，可以使用 输出参数 来从函数中返回两个值。输出参数会把方法输出的数据赋给自己，其他方面与引用参数相似。
<pre>
using System;

namespace hello
{
    class Program
    {
        /// <summary>
        ///  C#的参数传出out，RP
        /// </summary>
        /// <param name="a"></param>
        /// <param name="b"></param>
        public static void swap(out int a)
        {
            a = 10;
        }


        public static void Main(string[] args)
        {
            int a = 100;
            Console.WriteLine("a is {0}", a);


            swap(out a);

            Console.WriteLine("a is {0}", a);
            Console.ReadKey();
        }
   
    };
}
</pre>



- 局部变量是只能在函数内部访问到的，而字段可以在整个类中访问到,在外部声明可以在其他方法使用的时候进行调用，比如有另外一个方法想要调用max值即可直接使用；


- 一个用关键字 ref 标示，一个用 out 标示。

牵扯到数据是引用类型还是值类型。

一般用这两个关键字你是想调用一个函数将某个值类型的数据通过一个函数后进行更改。传 out 定义的参数进去的时候这个参数在函数内部必须初始化。否则是不能进行编译的。ref 和 out 都是传递数据的地址，正因为传了地址，才能对源数据进行修改。

一般情况下不加 ref 或者 out 的时候，传值类型的数据进去实际上传进去的是源数据的一个副本，也就是在内存中新开辟了一块空间，这里面存的值是与源数据相等的，这也就是为什么在传值类型数据的时候你如果不用 return 是无法修改原值的原因。但是你如果用了 ref,或者 out，这一切问题都解决了，因为他们传的是地址。

out 比起 ref 来说，还有一个用法就是可以作为多返回值来用，都知道函数只能有一个返回值，C#里，如果你想让一个函数有多个返回值，那么OUT能很容易解决。