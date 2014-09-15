MemoryCache用来在内存中缓存Bitmap，默认提供了以下两种实现供选择：
>* LruMemoryCache：内存缓存部分采用LRU（近期最少使用）算法来缓存Bimtap；
>* SoftReferenceMemoryCache：内存缓存部分采用软引用的方式来缓存Bitmap，由于从Android4.0起虚拟机将变得异常活跃，所以此种缓存方法已经失去了其应有的作用，所以不建议使用。

默认采用的是LruMemoryCache

###设置内存缓存容量
```java
// 新的容量为APP最大可用内存的十分之一
int newMemoryCacheSize = (int) (Runtime.getRuntime().maxMemory()/10);
Spear.with(context).setMemoryCache(new LruMemoryCache(newMemoryCacheSize));
```
默认的内存缓存容量为(int) (Runtime.getRuntime().maxMemory()/8)，也就是APP最大可用内存的八分之一

###自定义MemoryCache
实现MemoryCache接口并实现所有方法即可
自定义完成之后调用Spear.with(context).setMemoryCache(MemoryCache)设置即可