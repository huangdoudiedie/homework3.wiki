Welcome to the homework3 wiki!
制作九九乘法表原理
一、使用Python编程实现

代码如下：
for i in range(1, 10):
    for j in range(1, i + 1):
        print(f"{j}*{i}={i*j}", end="\t")
    print()
原理：

• 外层for循环for i in range(1, 10)控制行数，i从1变化到9，代表乘法表中的每一行。

• 内层for循环for j in range(1, i + 1)控制每行的列数，j的范围是从1到当前的行数i ，这样能保证只输出乘法表左下三角的内容。

• print(f"{j}*{i}={i*j}", end="\t")用于打印每个乘法表达式，end="\t"表示每个表达式之间用制表符分隔，使输出格式整齐。

• 内层循环结束后，print()用于换行，开始新的一行。
