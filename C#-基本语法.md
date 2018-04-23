Demo
<pre>
using System;

namespace RectangleApplication
{
    class Rectangle
    {
    public
        int m_length;
        int m_width;

        public void setLength(int length)
        {
            m_length = length;
        }
        public void setWidth(int width)
        {
            m_width = width;
        }

        public int GetArea()
        {
            return m_width * m_length;
        }

        public void Display()
        {
            Console.WriteLine("Length\t: {0}", m_length);
            Console.WriteLine("Width\t: {0}", m_width);
            Console.WriteLine("Area\t: {0}", GetArea());
            Console.ReadKey();
        }
    };

    class ExcuteRectangle
    {
        public static void Main(string[] args)
        {
            Rectangle rect = new Rectangle();


            rect.setLength(15);
            rect.setWidth(18);
            rect.m_length = 14;


            rect.GetArea();
            rect.Display();
        }
    };


}
</pre>
- public在C#中没有：  ，实际使用中和C++是相同的。

- C#{0}作用：  
<pre>
举个例子吧 
int a=1+1;
int b=2+2;
Console.Write("1+1={0},2+2={1}",a,b);
结果输出 1+1=2,2+2=4 
分析： {0} 代表a {1} 代表b  
稍微思考下  就能理解
</pre>




