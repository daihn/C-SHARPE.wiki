您可以重定义或重载 C# 中内置的运算符。因此，程序员也可以使用用户自定义类型的运算符。重载运算符是具有特殊名称的函数，是通过关键字 operator 后跟运算符的符号来定义的。与其他函数一样，重载运算符有返回类型和参数列表。



可重载和不可重载运算符

下表描述了 C# 中运算符重载的能力：
+, -, !, ~, ++, --	:smiley: \这些一元运算符只有一个操作数，且可以被重载。  
+, -, *, /, %	:smiley: 这些二元运算符带有两个操作数，且可以被重载。  
==, !=, <, >, <=, >=	:smile: 这些比较运算符可以被重载。  
&&, ||	:smiley: 这些条件逻辑运算符不能被直接重载。  
+=, -=, *=, /=, %=	:grin: 这些赋值运算符不能被重载。  
=, ., ?:, ->, new, is, sizeof, typeof	:laughing: 这些运算符不能被重载。  

<pre>
using System;

namespace hello
{
   class Box
   {
        public Box(int aa=0, int bb=0)
        {
            a = aa;
            b = bb;
        }

        public int a;
        public int b;
        
        public static Box operator +(Box A,Box B)
        {
            Box box = new Box();
            box.a = A.a + B.a;
            box.b = A.b + B.b;
            return box;
        }     
   }



    class Program
    {
        public static void Main(string[] args)
        {
            Box A = new Box(1,2);
            Box B = new Box(11,22);

            Box C = A + B;

            Console.WriteLine("Box.a = {0}, Box.b = {1}", C.a, C.b);

            Console.ReadKey();
        }
    }
}
</pre>