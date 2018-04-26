索引器（Indexer） 允许一个对象可以像数组一样被索引。当您为类定义一个索引器时，该类的行为就会像一个 虚拟数组（virtual array） 一样。您可以使用数组访问运算符（[ ]）来访问该类的实例。

<pre>
using System;

class IndexesNames
{
    private string[] nameList = new string[size];

    public IndexesNames()
    {
        for(int i =0; i < size; i++)
        {
            nameList[i] = "N.A";
        }
    }

    public string this[int index]
    {
        get
        {
            string temp;

            if(index >= 0 && index < size)
            {
                temp = nameList[index];
            }
            else
            {
                temp = "";
            }

            return temp;
        }

        set
        {
            if (index >= 0 && index < size)
            {
                nameList[index] = value;
            }
        }
    }

    public static int size = 10;
    public static void Main(string[] args)
    {
        IndexesNames name = new IndexesNames();

        name[0] = "Saber";
        name[1] = "Lancer";
        name[2] = "Archer";
        name[3] = "Rider";
        name[4] = "Caster";
        name[5] = "Assassin";
        name[6] = "Berserker";
        name[7] = "";

        for(int i = 0; i < IndexesNames.size; i++)
        {
            Console.WriteLine(name[i]);
        }

        Console.ReadKey();
    }

    
}
</pre>
