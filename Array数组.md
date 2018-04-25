Array 类是 C# 中所有数组的基类，它是在 System 命名空间中定义。Array 类提供了各种用于数组的属性和方法。

### Array 类中一些最常用的属性：
- IsFixedSize   :grinning: 获取一个值，该值指示数组是否带有固定大小。
- IsReadOnly    :grinning: 获取一个值，该值指示数组是否只读。
- Length        :grinning: 获取一个 32 位整数，该值表示所有维度的数组中的元素总数。
- LongLength    :grinning: 获取一个 64 位整数，该值表示所有维度的数组中的元素总数。
- Rank          :grinning: 获取数组的秩（维度）。

Array 类的方法

### Array 类中一些最常用的方法：
- Clear         :grinning: 根据元素的类型，设置数组中某个范围的元素为零、为 false 或者为 null。
- Copy(Array, Array, Int32) :grinning: 从数组的第一个元素开始复制某个范围的元素到另一个数组的第一个元素位置。长度由一个 32 位整数指定。
- CopyTo(Array, Int32)      :grinning: 从当前的一维数组中复制所有的元素到一个指定的一维数组的指定索引位置。索引由一个 32 位整数指定。
- GetLength                 :grinning: 获取一个 32 位整数，该值表示指定维度的数组中的元素总数。
- GetLongLength             :grinning: 获取一个 64 位整数，该值表示指定维度的数组中的元素总数。
- GetLowerBound             :grinning: 获取数组中指定维度的下界。
- GetType                   :grinning: 获取当前实例的类型。从对象（Object）继承。
- GetUpperBound             :grinning: 获取数组中指定维度的上界。
- GetValue(Int32)           :grinning: 获取一维数组中指定位置的值。索引由一个 32 位整数指定。
- IndexOf(Array, Object)    :grinning: 搜索指定的对象，返回整个一维数组中第一次出现的索引。
- Reverse(Array)            :grinning: 逆转整个一维数组中元素的顺序。
- SetValue(Object, Int32)   :smile: 给一维数组中指定位置的元素设置值。索引由一个 32 位整数指定。
- Sort(Array)               :grinning: 使用数组的每个元素的 IComparable 实现来排序整个一维数组中的元素。
- ToString                  :grinning: 返回一个表示当前对象的字符串。从对象（Object）继承。

  
demo
<pre>
using System;

namespace hello
{
    class Program
    {
        void print(params int[] array)
        {
            foreach(decimal i in array)
            {
                Console.Write(i + "  ");
            }
            Console.WriteLine();
        }

        public static void Main(string[] args)
        {
            int[] list = { 23, 56, 3, 12, 34, 12, 22, 3333, 25, 78, 9, 0, 11};

            //sort before
            Console.WriteLine("Sort before");
            foreach(decimal i in list)
            {
                Console.Write(i + "  ");
            }
            Console.WriteLine();

            Program p = new Program();
            // sort
            Console.WriteLine("Sort");
            Array.Sort(list);
            p.print(list);


            //reverse
            Console.WriteLine("Reverse");
            Array.Reverse(list);
            p.print(list);

            Console.ReadKey();
        }
    };
}
</pre>