C# 常量  

常量是固定值，程序执行期间不会改变。常量可以是任何基本数据类型，比如整数常量、浮点常量、字符常量或者字符串常量，还有枚举常量。  

常量可以被当作常规的变量，只是它们的值在定义后不能被修改，也属于字面量。

Convert.ToDouble 与 Double.Parse 的区别。  
实际上 Convert.ToDouble 与 Double.Parse 较为类似，实际上 Convert.ToDouble内部调用了 Double.Parse：

(1)对于参数为null的时候：

    Convert.ToDouble参数为 null 时，返回 0.0；
    Double.Parse 参数为 null 时，抛出异常。 

(2)对于参数为""的时候：

    Convert.ToDouble参数为 "" 时，抛出异常；
    Double.Parse 参数为 "" 时，抛出异常。 

(3)其它区别：
    Convert.ToDouble可以转换的类型较多；
    Double.Parse 只能转换数字类型的字符串。
    Double.TryParse 与 Double.Parse 又较为类似，但它不会产生异常，转换成功返回 true，转换失败返回 false。最后一个参数为输出值，如果转换失败，输出值为 0.0。 