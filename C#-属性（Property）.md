属性（Property） 是类（class）、结构（structure）和接口（interface）的命名（named）成员。类或结构中的成员变量或方法称为 域（Field）。属性（Property）是域（Field）的扩展，且可使用相同的语法来访问。它们使用 访问器（accessors） 让私有域的值可被读写或操作。  
属性（Property）不会确定存储位置。相反，它们具有可读写或计算它们值的 访问器（accessors）。  
例如，有一个名为 Student 的类，带有 age、name 和 code 的私有域。我们不能在类的范围以外直接访问这些域，但是我们可以拥有访问这些私有域的属性。

访问器（Accessors）

属性（Property）的访问器（accessor）包含有助于获取（读取或计算）或设置（写入）属性的可执行语句。访问器（accessor）声明可包含一个 get 访问器、一个 set 访问器，或者同时包含二者。

<pre>
// 声明类型为 string 的 Code 属性
using System;

class Test
{
    private string name = "unknow";
    private string code = "001";
    private int age = 0;

   public string Name
    {
        get
        {
            return name;
        }

        set
        {
            name = value;
        }
    }

    public string Code
    {
        set
        {
            code = value;
        }
        get
        {
            return code;
        }
    }
    
    public int Age
    {
        set
        {
            age = value;
        }
        get
        {
            return age;
        }
    }

    public override string ToString()
    {
        return "Code = " + Code + ", Name = " + Name + ", Age = " + Age;
    }

    public static void Main(string[] args)
    {
        Test t = new Test();
        t.Code = "002";
        t.Name = "LiLei";
        t.Age = 18;

        string str1 = t.ToString();
        Console.WriteLine(str1);

        t.Age++;

        string str2 = t.ToString();
        Console.WriteLine(str2);

        Console.ReadKey();
    }
}
</pre>

- 抽象属性（Abstract Properties）

抽象类可拥有抽象属性，这些属性应在派生类中被实现  
<pre>
using System;

public abstract class People
{
    public abstract string Name
    {
        set;
        get;
    }
    public abstract int Age
    {
        set;
        get;
    }
}

class Student : People
{
    public override string Name
    {
        get
        {
            return name;
        }
  
        set
        {
            name = value;
        }
    }

    public override int Age
    {
        get
        {
            return age;
        }

        set
        {
            age = value;
        }
    }

    public string Code
    {
        set
        {
            code = value;
        }
        get
        {
            return code;
        }
    }

    private string name;
    private int age;
    private string code;

    public override string ToString()
    {
        return "Code = " + code + "  " + "Name = " + name + "  " + "Age = " + age + "  ";
    }

    public static void Main(string[] args)
    {
        Student t = new Student();

        t.Code = "001";
        t.Age = 18;
        t.Name = "HanMeiMei";
        string str = t.ToString();
        Console.WriteLine(str);

        t.Age++;
        str = t.ToString();
        Console.WriteLine(str);

        Console.ReadKey();
    }
}
</pre>

总结：大同小异。