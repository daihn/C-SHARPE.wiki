- C#中Ｍain函数为什么要static？
    假设没有static关键字,那意味着需要用生成一个实例后才可以调用这个Ｍain方法,而Ｍain方法是程序入口点，你没有进入Ｍain方法,自然无法生成一个实例,既然没有实例，那就无法调用Ｍain函数，岂不矛盾?所以Ｍain函数被设置为static.  

- C#控制台应用程序中 Main方法怎么调用非static函数？  
  demo
<pre>
class Program
    {
        static void Main(string[] args)
        {
            Program p = new Program();
            p.Print();

        }

        void Print()
        {
            Console.WriteLine("Print");
        }
    }
</pre>