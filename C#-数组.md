- 数组是一个存储相同类型元素的固定大小的顺序集合。数组是用来存储数据的集合，通常认为数组是一个同一类型变量的集合。  
- 一维数组：
  声明：datatype[] arrayName;  
  初始化：double[] balance = new double[10];
  赋值：balance[0] = 4500.0;

- C# 多维数组
  C# 支持多维数组。多维数组又称为矩形数组。  
  二维数组声明：string [,] names;  
  三维数组声明：int [ , , ] m = new int[1,2,3];

demo
<pre>
using System;

namespace hello
{
    class Program
    {
        public static void Main(string[] args)
        {
            int[,] array = new int[2,1];

            int t = 0;
            for (int i = 0; i < 2; i++)
            {
                for (int j = 0; j < 1; j++)
                {
                    array[i,j] = ++t;
                }
            }

            foreach(int num in array)
            {
                Console.WriteLine(num);
            }

            for (int i = 0; i < 2; i++)
            {
                for (int j = 0; j < 1; j++)
                {
                    Console.WriteLine("a[{0}][{1}] == {2}", i , j , array[i, j]);
                }
            }
           
            Console.ReadKey();
        }
   
    };
}
</pre>


- C# 交错数组
您可以初始化一个交错数组，如下所示：
int[][] scores = new int[2][]{new int[]{92,93,94},new int[]{85,66,87,88}};

demo2
<pre>
using System;

namespace hello
{
    class Program
    {
        public static void Main(string[] args)
        {
            int[][] array = new int[][] { new int[]{1,2}, new int[] {3,4} };

            int t = 0;
            for(int i=0;i<2;i++)
            {
                for(int j=0;j<2;j++)
                {
                    Console.WriteLine("array[{0}][{1}] == {2}", i, j, array[i][j]);
                }
            }
            
           
            Console.ReadKey();
        }
   
    };
}
</pre>

// 声明一个交错数组 a，a 中有三个元素，分别是 a[0],a[1],a[2] 每个元素都是一个数组  
int[][] a = new int[3][];   
//以下是声明交错数组的每一个元素的，每个数组的长度可以不同  
a[0] = new int[] { 1,2,3 };  
a[1] = new int[] { 4,5,6,7,8 };  
a[2] = new int[] { 9, 10, 11, 12, 13, 14, 15, 16, 17, 18 };  

- C# 传递数组给函数  
demo3  
<pre>
using System;

namespace hello
{
    class Program
    {
        public static void print(int[] array)
        {
            foreach(decimal i in array)
            {
                Console.WriteLine(i);
            }
        }

        public static void Main(string[] args)
        {
            int[] array = new int[] { 1, 2, 3, 4, 5 };

            print(array);
           
            Console.ReadKey();
        }
   
    };
}
</pre>
有时，当声明一个方法时，您不能确定要传递给函数作为参数的参数数目。C# 参数数组解决了这个问题，参数数组通常用于传递未知数量的参数给函数。

params 关键字

在使用数组作为形参时，C# 提供了 params 关键字，使调用数组为形参的方法时，既可以传递数组实参，也可以传递一组数组元素。params 的使用格式为：

public 返回类型 方法名称( params 类型名称[] 数组名称 )

<pre>
using System;

namespace hello
{
    class Program
    {
        public static void change(params int[] array)
        {
            for (int i=0; i < array.Length; i++)
            {
                array[i]++;
            }
        }


        public static void print(int[] array)
        {
            foreach(decimal i in array)
            {
                Console.WriteLine(i);
            }
        }

        public static void Main(string[] args)
        {
            int[] array = new int[] { 1, 2, 3, 4, 5 };
            change(array);
            print(array);
           
            Console.ReadKey();
        }
   
    };
}
</pre>

**params关键字后面不能有其他参数了。**

### params 用法补充：
    1.带 params 关键字的参数类型必须是一维数组，不能使用在多维数组上；
    2.不允许和 ref、out 同时使用；
    3.带 params 关键字的参数必须是最后一个参数，并且在方法声明中只允许一个 params 关键字。
    4.不能仅使用 params 来使用重载方法。
    5.没有 params 关键字的方法的优先级高于带有params关键字的方法的优先级 