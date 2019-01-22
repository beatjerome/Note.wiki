1.cin输入和cout输出可能会带来超时,最好还是使用纯C的scanf和printf.  
不能在同一个程序当中使用cout和printf.

2.**整型int**: 在10\^9范围内都可以定义为int类型,否则需要用其他形式.  
  **长整形long long**: int不够用就使用long long,不然使用数组.  
  **浮点型float**: 有效精度6-7位  
  **双精度double**: 有效精度15-16位
  使用的时候直接使用double来存储浮点数！  

3.小写字母比大写字母大32（ASCII)  
**a=A+32**  

4.字符常量用‘’，例如‘c'  
 转义字符：\n换行，\0空字符  

5.C中字符串用“”，C++直接使用string  

6.bool型在C中要使用头文件#include<stdbool.h>,C++中可以直接使用  

7.强制类型转换，char c (int)c  

8.%.1f保留一位小数输出  

9.宏定义  
`#define pi 3.14  `  
` const int a=3;`  

10.条件运算符  
A？B：C---- A为真执行B，否则执行C  

11.scanf除了读取char数组之外，其他都需要加&，包括int数组！  
在使用%s读取的时候，空格和换行是结束标志，同时%c可以读入空格和换行  

12.double类型，scanf用的是%lf，printf用的是%f  

13.printf输出格式：  
%md以m位输出，不足空格补齐  
%0md以m位输出，不足0补齐  
%.mf保留m位小数输出  

14.getchar()用于输入单个字符，putchar()用于输出单个字符  

15.#include<math.h>  
fabs(double x),对double取绝对值  
floor(double x),对double向下取整  
ceil(double x),向上取整  
pow(double r,double p)，次方函数r的p次方  
sqrt(double x),平方根
log(double x),自然对数为底对数  
sin(double x),cos(double x),tan(double x),三角  
round(double x),四舍五入  

16.冒泡排序：每趟将最大数交换到最右边  

17.memset()函数，对数组每个元素赋相同值  
int a[5];  
memset(a,0,sizeof(a));  
// a[5]:0 0 0 0 0  

18.#include<string.h>  
strlen(),第一个\0前字符个数  
strcmp(),返回两个字符串大小比较结果(字典序）  
strcat(str1,str2),拼接字符串,str2接到str1后面  

19.ssscanf(str,"%d",&n),将str内容以%d形式读入n  
sprintf(str,"%d",n),将n以%d读到str各位中  

20.while...EOF型，使用ctrl+Z结束输入测试  

  



