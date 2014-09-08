####6.DiskCache（磁盘缓存器）
DiskCache用来将图片缓存在本地磁盘上，方便下次读取。特点是可以设置最大容量并自动清除不活跃的缓存文件，默认提供了LruDiskCache实现。

你可以通过DiskCache的setDir(File)方法来自定义缓存目录