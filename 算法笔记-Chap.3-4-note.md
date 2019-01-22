```
1.选择排序，复杂度O(n^2)  
算法思想：在从1-n中，每次找出其中最小的一个元素放到当前寻找队列的最前面.  
简略：  

for(int i=1;i<=n;i++){  
     int k=i;
     for(int j=i;j<=n;j++)
        if(a[j]<a[k])
           k=j;
     int temp=a[k];
     a[k]=a[i];
     a[i]=temp;
}


2.插入排序,复杂度O(n^2) 
算法思想：分块，左边是排好序的右边是未排序的，每次从右边调入一个到左边排序，找到位置即完成排序.  
简略：  

 
for(int i=2;i<=n;i++){
    int temp=a[i];
    int j=i;
    while(j>1&&temp<a[j-1]){
       a[j]=a[j-1];
       j--;
    }
    a[j]=temp;
}


3.在做题的时候只需要使用C中的qsort函数或者C++的sort排序就行了.  

4.sort()的使用  
首先，使用sort函数进行排序，必须要加上#include<algorithm>以及using namespace std;  
**sort(首元素地址，尾元素地址的下一个地址，比较函数(非必需)) **  
如果不要比较函数，默认就是对元素区间递增排序.

cmp函数  
bool cmp(类型a，类型b）{
 ...比较过程(return a>b)
}

5.容器的排序
在STL标准容器当中，只有vector，string，deque可以用sort  

6.strcmp()用来比较两个char型数组的字典序大小，这个在编写cmp比较函数是比较常用的。  

7.散列思想，空间换时间，读取时就进行处理，可以降低时间复杂度。       
**直接把输入的数作为数组的下标来对这个数进行各种统计**  





