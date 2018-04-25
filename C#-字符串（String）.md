在 C# 中，您可以使用字符数组来表示字符串，但是，更常见的做法是使用 string 关键字来声明一个字符串变量。string 关键字是 System.String 类的别名。  
demo
<pre>

using System;

namespace hello
{
    class Program
    {
        public static void Main(string[] args)
        {
            // new string 
            char[] list = { '8','7','6','5','4','3','2','1'};
            string strList = new string(list);
            Console.WriteLine(list);

            // string.join
            string[] ch = {"hello", "world", "comes", "from", "sb" };
            string message = String.Join(" ",ch);
            Console.WriteLine(message);

            // date time
            DateTime datetime = new DateTime(2018,4,25,9,46,50);
            string chat = String.Format("{0:D}\t{0:T}",datetime);

            Console.WriteLine(chat);
            Console.ReadKey();
        }
    };
}
</pre>


0：d后面的d是指这个值的格式，就是说i的值要用short date格式。
     (d) Short date: . . . . . . . {0:d}
        (D) Long date:. . . . . . . . {0:D}
        (t) Short time: . . . . . . . {0:t}
        (T) Long time:. . . . . . . . {0:T}
        (f) Full date/short time: . . {0:f}