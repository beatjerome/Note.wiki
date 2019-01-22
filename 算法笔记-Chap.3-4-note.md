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

