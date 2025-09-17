# Data-Structures-Comparison-of-Advantages-and-Disadvantages
数据结构优缺点比较

1数据结构
(1)数组array：
优点:最快速检索O(1)
缺点:无法增长；插入，删除慢O(n)
(2)动态数组：
C#:list
优点:可增长
(3)链表linklist
C#:linkList
（4）哈希表
概念：键值对
C#:dictionary<string,int> foo;hashset<int> foo;
优点：快：查询插入移除全部O(1)
哈希碰撞：好的哈希函数可以减少甚至避免哈希碰撞；链表
缺点：没有数组快；
无法排序；
有很多隐藏成本：字符串哈希
（5）队列，栈
先进先出
后进后出
（6）二叉树
快速搜索插入删除：log(n)
（7）堆
优先队列
