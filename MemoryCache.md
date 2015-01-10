MemoryCache用来在内存中缓存Bitmap，默认的实现是LruMemoryCache

###LruMemoryCache
LruMemoryCache采用LRU（近期最少使用）算法来缓存Bimtap；

####设置内存缓存最大容量
```java
// 新的容量为APP最大可用内存的十分之一
int newMemoryCacheSize = (int) (Runtime.getRuntime().maxMemory()/10);
Spear.with(context).getConfiguration().setMemoryCache(new LruMemoryCache(newMemoryCacheSize));
```
默认的内存缓存容量为(int) (Runtime.getRuntime().maxMemory()/8)，也就是APP最大可用内存的八分之一

###自定义MemoryCache
实现MemoryCache接口并实现所有方法即可
自定义完成之后调用Spear.with(context).getConfiguration().setMemoryCache(MemoryCache)设置即可