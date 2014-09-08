####7.MemoryCache（内存缓存器）
MemoryCache用来在内存中缓存Bitmap，默认提供了以下两种实现供选择（默认采用的是LruMemoryCache）：
>* LruMemoryCache：内存缓存部分采用LRU（近期最少使用）算法来缓存Bimtap；
>* SoftReferenceMemoryCache：内存缓存部分采用软引用的方式来缓存Bitmap，由于从Android4.0起虚拟机将变得异常活跃，所以此种缓存方法已经失去了其应有的作用，所以不建议使用。

你可以通过LruMemoryCache的构造函数实现自定义内存缓存最大容量，默认为可用内存的八分之一