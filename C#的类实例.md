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

            rect.GetArea();
            rect.Display();
        }
    };


}
</pre>