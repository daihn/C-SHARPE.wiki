C# 提供了下列内置的类型转换方法：
- ToBoolean  如果可能的话，把类型转换为布尔型。
- ToByte  把类型转换为字节类型。
- ToChar   如果可能的话，把类型转换为单个 Unicode 字符类型。
- ToDateTime  把类型（整数或字符串类型）转换为 日期-时间 结构。
- ToDecimal  把浮点型或整数类型转换为十进制类型。
- ToDouble  把类型转换为双精度浮点型。
- ToInt16  把类型转换为 16 位整数类型。
- ToInt32  把类型转换为 32 位整数类型。
- ToInt64  把类型转换为 64 位整数类型。
- ToSbyte  把类型转换为有符号字节类型。
- ToSingle  把类型转换为小浮点数类型。
- ToString  把类型转换为字符串类型。
- ToType  把类型转换为指定类型。
- ToUInt16  把类型转换为 16 位无符号整数类型。
- ToUInt32  把类型转换为 32 位无符号整数类型。
- ToUInt64 把类型转换为 64 位无符号整数类型。
<pre>
using System;

namespace hello
{
    class Program
    {
        public static void Main(string[] args)
        {
            try
            {
                /// 字符串转换为数字
                string dateString = "20180424";
                Console.WriteLine(Convert.ToInt16(dateString));


                /// 数字转换为字符串
                ulong num = 110;
                Console.WriteLine(num.ToString());
                
                /// 异常项
                string fuck = "李强是个好人";
                Console.WriteLine(Convert.ToUInt64(fuck));
            }
            catch(Exception e)
            {
                Console.WriteLine(e);
                Console.WriteLine("大连东软李强是个SB");
                Console.WriteLine("一只仓库的狗，蒋涛的狗儿子");
            }
            Console.ReadKey();
        }
    };
}
</pre>

Convert.ToInt32() 与 int.Parse() 的区别

没搞清楚 Convert.ToInt32 和 int.Parse() 的细细微区别时千万别乱用，否则可能会产生无法预料的结果，举例来说：假如从 url 中取一个参数 page 的值，我们知道这个值是一个 int，所以即可以用 Convert.ToInt32(Request.QueryString["page"])，也可以用 int.Parse(Request.QueryString["page"])，但是如果 page 这个参数在 url 中不存在，那么前者将返回 0，0 可能是一个有效的值，所以你不知道 url 中原来根本就没有这个参数而继续进行下一下的处理，这就可能产生意想不到的效果，而用后一种办法的话没有 page 这个参数会抛出异常，我们可以捕获异常然后再做相应的处理，比如提示用户缺少参数，而不是把参数值当做 0 来处理。

(1) 这两个方法的最大不同是它们对 null 值的处理方法： Convert.ToInt32(null) 会返回 0 而不会产生任何异常，但 int.Parse(null) 则会产生异常。 
