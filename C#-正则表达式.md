正则表达式 是一种匹配输入文本的模式。.Net 框架提供了允许这种匹配的正则表达式引擎。模式由一个或多个字符、运算符和结构组成。  
定义正则表达式

下面列出了用于定义正则表达式的各种类别的字符、运算符和结构。  
  字符转义 :grinning: 字符类 :grinning: 定位点 :grinning: 分组构造 :grinning: 限定符 :grinning: 反向引用构造 :grinning: 备用构造 :grinning: 替换 :grinning: 杂项构造  

- 字符转义：
  正则表达式中的反斜杠字符（\）指示其后跟的字符是特殊字符，或应按原义解释该字符。

下表列出了转义字符：  
字符类

字符类与一组字符中的任何一个字符匹配。

下表列出了字符类：  

 ![image](https://github.com/daihn/C-SHARPE/blob/master/1.PNG)

太JB难了，详见http://www.runoob.com/csharp/csharp-regular-expressions.html
百度百科讲的也不错。https://baike.baidu.com/item/%E6%AD%A3%E5%88%99%E8%A1%A8%E8%BE%BE%E5%BC%8F/1700215?fr=aladdin

<pre>
using System;
using System.Text.RegularExpressions;

public class Example
{
   public static void Main()
   {
      string input = "1851 1999 1950 1905 2003 2005 1925";
      string pattern = @"(?<=19)\d{2}\b";

      foreach (Match match in Regex.Matches(input, pattern))
         Console.WriteLine(match.Value);
   }
}
</pre>



