C# 封装
封装 被定义为"把一个或多个项目封闭在一个物理的或者逻辑的包中"。在面向对象程序设计方法论中，封装是为了防止对实现细节的访问。
抽象和封装是面向对象程序设计的相关特性。抽象允许相关信息可视化，封装则使开发者实现所需级别的抽象。
C# 封装根据具体的需要，设置使用者的访问权限，并通过访问修饰符 来实现。

一个 访问修饰符 定义了一个类成员的范围和可见性。C# 支持的访问修饰符如下所示：
public：所有对象都可以访问；
private：对象本身在对象内部可以访问；
protected：只有该类对象及其子类对象可以访问
internal：同一个程序集的对象可以访问；
protected internal：访问限于当前程序集或派生自包含类的类型。

demo  
<pre>
using System;

namespace hello
{
    class Program
    {
        public class A
        {
            public int aa;
            private int bb;
            public
                int a;
            int b;
        };

        private class B
        {
            public int aa;
            private int bb;
            public
                int a;
            int b;
        };

        public static void Main(string[] args)
        {
            A aaa = new A();

            aaa.aa = 10;
            Console.WriteLine();

            // 完全用不了
            B bbb = new B();

        }
    };
}
</pre>




比如说：一个人A为父类，他的儿子B，妻子C，私生子D（注：D不在他家里）

如果我们给A的事情增加修饰符：

    public事件，地球人都知道，全公开
    protected事件，A，B，D知道（A和他的所有儿子知道，妻子C不知道）
    private事件，只有A知道（隐私？心事？）
    internal事件，A，B，C知道（A家里人都知道，私生子D不知道）
    protected internal事件，A，B，C，D都知道,其它人不知道

- Protected 访问修饰符
Protected 访问修饰符允许子类访问它的基类的成员变量和成员函数。这样有助于实现继承。我们将在继承的章节详细讨论这个。更详细地讨论这个。
- Internal 访问修饰符

Internal 访问说明符允许一个类将其成员变量和成员函数暴露给当前程序中的其他函数和对象。换句话说，带有 internal 访问修饰符的任何成员可以被定义在该成员所定义的应用程序内的任何类或方法访问。

