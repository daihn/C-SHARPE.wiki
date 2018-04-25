一个 文件 是一个存储在磁盘中带有指定名称和目录路径的数据集合。   
当打开文件进行读写时，它变成一个流。 从根本上说，流是通过通信路径传递的字节序列。  
有两个主要的流：输入流 和 输出流。输入流用于从文件读取数据（写操作），输出流用于向文件写入数据（读操作）。

C# I/O 类

System.IO 命名空间有各种不同的类，用于执行各种文件操作，如创建和删除文件、读取或写入文件，关闭文件等。

下表列出了一些 System.IO 命名空间中常用的非抽象类：
I/O 类	描述
- BinaryReader	:grinning: 从二进制流读取原始数据。  
- BinaryWriter	:grinning: 以二进制格式写入原始数据。  
- BufferedStream :grinning: 字节流的临时存储。  
- Directory	:grinning: 有助于操作目录结构。  
- DirectoryInfo	:grinning: 用于对目录执行操作。  
- DriveInfo	:grinning: 提供驱动器的信息。  
- File	:grinning: 有助于处理文件。  
- FileInfo	:grinning: 用于对文件执行操作。  
- FileStream	:grinning: 用于文件中任何位置的读写。  
- MemoryStream	:grinning: 用于随机访问存储在内存中的数据流。 
- Path	:grinning: 对路径信息执行操作。  
- StreamReader	:grinning: 用于从字节流中读取字符。  
- StreamWriter	:grinning: 用于向一个流中写入字符。  
- StringReader	:grinning: 用于读取字符串缓冲区。  
- StringWriter	:grinning: 用于写入字符串缓冲区。  

- C# 文本文件的读写实例
<pre>
using System;
using System.IO;

namespace FileApplication
{
    class Program
    {
        public static void Main(string[] args)
        {
            try
            {
                using (StreamReader sr = new StreamReader("D:\\1.txt"))
                {
                    string line;
                    while( (line = sr.ReadLine()) != null)
                    {
                        Console.WriteLine(line);
                    }
                }
            }
            catch(Exception e)
            {
                Console.WriteLine("The file could not be read:");
                Console.WriteLine(e.Message);
            }
            finally
            {
                Console.ReadKey();
            }
        }
    }
}
</pre>

write example  
<pre>
using System;
using System.IO;

namespace FileApplication
{
    class Program
    {
        public static void Main(string[] args)
        {
            try
            {
                string[] name = { "LiLei", "HanMeiMei", "Jim"};

                using (StreamWriter sw = new StreamWriter(@"D:\2.txt"))
                {
                    foreach(string str in name)
                    {
                        sw.WriteLine(str);
                    }
                }
            }
            catch(Exception e)
            {
                Console.WriteLine("The file could not be write:");
                Console.WriteLine(e.Message);
            }
            finally
            {
                Console.WriteLine("write over");
                Console.ReadKey();
            }
        }
    }
}
</pre>

<pre>
using System;
using System.IO;

namespace WindowsFileApplication
{
    class Program
    {
        static void Main(string[] args)
        {
            // 创建一个 DirectoryInfo 对象
            DirectoryInfo mydir = new DirectoryInfo(@"c:\Windows");

            // 获取目录中的文件以及它们的名称和大小
            FileInfo[] f = mydir.GetFiles();
            foreach (FileInfo file in f)
            {
                Console.WriteLine("File Name: {0} Size: {1}",
                    file.Name, file.Length);
            }
            Console.ReadKey();
        }
    }
}
</pre>