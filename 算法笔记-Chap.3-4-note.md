1.选择排序，复杂度O(n^2)  
算法思想：在从1-n中，每次找出其中最小的一个元素放到当前寻找队列的最前面.  
简略：  
````
for(int i=1;i<=n;i++){  
     int k=i;
     for(int j=i;j<=n;j++)
        if(a[j]<a[k])
           k=j;
     int temp=a[k];
     a[k]=a[i];
     a[i]=temp;
}
```

2.插入排序,复杂度O(n^2) 
算法思想：分块，左边是排好序的右边是未排序的，每次从右边调入一个到左边排序，找到位置即完成排序.  
简略：  
```
for(int i=2;i<=n;i++){
    int temp=a[i];
    int j=i;
    while(j>1&&temp<a[j-1]){
       a[j]=a[j-1];
       j--;
    }
    a[j]=temp;
}
```


