- 整数类型	sbyte、byte、short、ushort、int、uint、long、ulong 和 char
- 浮点型	        float 和 double
- 十进制类型	decimal
- 布尔类型	true 或 false 值，指定的值
- 空类型	        可为空值的数据类型

接受来自用户的值
System 命名空间中的 Console 类提供了一个函数 ReadLine()，用于接收来自用户的输入，并把它存储到一个变量中。

例如：
<pre>
int num;
num = Convert.ToInt32(Console.ReadLine());
</pre>