####2.4.1
>* 去除了一个潜在的BUG，之前如果你第一次调用ImageLoader.getInstance()是在非主线程中的话将会抛出异常，现在不会了

####2.4.0
>* 默认的BitmapDisplayer不再采用FadeInBitmapDisplayer，而采用了新增的DefaultBitmapDisplayer
>* FadeInBitmapDisplayer改名为OriginalFadeInBitmapDisplayer
>* ZoomInBitmapDisplayer和ZoomOutBitmapDisplayer增加了几个构造函数，方便自定义缩放比例和插值器
>* 新增DefaultBitmapDisplayer和ColorFadeInBitmapDisplayer
>* 新增TailorBitmapProcessor
>* LruMemoryCache增加LruMemoryCache(int maxSize)构造函数，方便自定义内存缓存容量
>* download()、load()、display()都增加了多种重载函数，方便直接加载不同类型的图片

####2.3.6
>* 修复进度更新延迟很严重BUG
>* 默认关闭进度更新功能，你可以通过Options.setEnableProgressCallback(true)方法开启

####2.3.5
>* 增加Downloader来管理图片下载，删除了HttpClientCreator
>* 当请求已经取消时新的Downloader将不再读取数据，这么做是为了更快的处理新的请求
>* 修复当同一个下载地址被多次请求时从第二个开始的请求可能会失败的BUG。原因是在第一个请求正在写入数据的过程中，第二个请求发起了，第二个请求检测到已经有了缓存文件，于是就去读取并解码。但实际上这时候的缓存文件是不完整的，所以就会解码失败。

####2.3.4
>* ImageLoader和DiskCache中增加``public File getCacheFileByUri(String uri)``方法，方便开发者将缓存图片用作它途

####2.3.3
>* ImageLoader类增加清除缓存的方法
>* 当检查ContentType发现不是图片时抛出异常并在控制台打印，方便开发者发现问题
>* HttpClient增加UserAgent，防止个别网站由于没有UserAgent而导致下载失败
>* 优化默认提供的三种处理器的处理效果，特别是倒影处理器，当限制处理尺寸时，会截取原图中的一部分来绘制倒影图片，保证不会显示变形

####2.3.2
>* 当无需取消的时候更新其DisplayListener
>* 优化网络部分，解决会偶尔解码失败的bug
>* DisplayOptions增加设置是否使用BitmapProcessor处理默认图片的方法

####2.3.1
>* 本次更新主要是重命名一些方法和参数，以及补充一下注释，详情请参考示例代码

####2.3.0
>* 重新梳理代码处理逻辑
>* 增加load()和download()方法
>* 优化CircleBitmapProcessor和RoundedCornerBitmapProcessor处理逻辑
>* 整体大升级，提高稳定性以及处理效率

####2.2.1
>* 更新版权信息
>* 重命名SimpleBitmapDecoder为BaseBitmapDecoder

####2.2.0
>* 去掉初始化方法（init(Context)），不再需要初始化
>* getInstance()方法增加Context参数，初始化的工作移到了这里