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
  

当一个精度高的数据类型与一个精度低的数据类型进行运算时，定义运算结果的变量类型必须与精度最高的变量类型相同。  
这是为了防止在运算过程中造成数据丢失。  
如果左值的精度小于右侧表达式中最大的数值的数据精度，则在C#中必定会报错。 