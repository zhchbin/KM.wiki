## 结构体中的位段

> 在声明时，位段成员必须是int、signed int或unsigned int类型，且在成员名的后面是一个冒号和一个整数，整数规定了成员所占用的位数。

```c
struct CHAR {
  unsigned int ch   : 8;    //8位
  unsigned int font : 6;    //6位
  unsigned int size : 18;   //18位
};
struct CHAR ch1;
```