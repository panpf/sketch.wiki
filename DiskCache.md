DiskCache用来在本地磁盘上缓存图片。默认实现是LruDiskCache，其根据文件最后修改时间实现了LRU算法。

###配置
DiskCache定义了以下方法可供实现自定义配置
>* setDiskCacheDir(File)：设置磁盘缓存文件存放目录，默认为当前应用缓存目录下的spear文件夹
>* setReserveSize(int)：设置保留空间，单位字节，当磁盘剩余空间小于给定值的时候就会自动回收最少使用的图片，默认为100M
>* setMaxsize(int): 设置本地缓存可用的最大容量，默认为-1（无限制）

###自定义DiskCache
DiskCache中各个方法的用处
>* setDiskCacheDir(File)：设置缓存目录
>* createCacheFile(DownloadRequest)：根据缓存目录和uri创建一个缓存文件，重点是你要检查缓存文件是否存在并且是否已过期，过期的话就删了
>* applyForSpace(long)：申请空间，如果本地存储一张图片需要100KB，那么在正式下载之前就会调用此方法请求申请空间，如果空间不够用了你就要根据一定的原则清除其它的缓存文件，直到空间足够为止，另外你需要保证剩余空间大于等于reserveSize
>* setReserveSize(int)：设置保留空间，单位字节，用于在申请空间的时候协助计算
>* clear()：清楚所有缓存文件
>* getCacheFileByUri(String)：根据URI创建缓存文件
>* setMaxsize(int): 设置本地缓存可用的最大容量，默认为-1（无限制）

你在自定义DiskCache的时候一定要好好的实现上述方法
自定义完成之后调用Spear.width(context).getConfiguration().setDiskCache(DiskChche)方法设置即可