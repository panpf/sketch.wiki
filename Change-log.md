###2.0.0
**download**
>* ``优化``. 默认连接超时时间改为20秒

**process**
>* ``修复``. 修复当遇到1:1比例的图片，但resize比例不是1:1的时候，在裁剪默认图时横向没有居中的BUG。对于所有使用CutImageProcessor.findMappingRect()计算srcRect的ImageProcessor都将得到修复
>* ``新增``. 新增GaussianBlurImageProcessor，能够对图片进行高斯模糊并变暗处理并可自定义模糊半径

**display**
>* ``优化``. TransitionImageDisplayer会忽略RecycleGifDrawable
>* ``优化``. TransitionImageDisplayer在display的时候，如果ImageView没有旧的drawable就用一张透明的图片代替
>* ``新增``. TransitionImageDisplayer、ColorTransitionImageDisplayer、ZoomInImageDisplayer、ZommOutImageDisplayer等增加了一些get、set方法

**cache**
>* ``优化``. 磁盘缓存最大容量默认为100M
>* ``新增``. MemoryCache增加getSize()、getMaxSize()方法
>* ``新增``. DiskCache增加getSize()、getMaxSize()、getReserveSize()方法
>* ``修改``. DiskCache.setDiskCacheDir()方法重命名为DiskCache.setCacheDir()
>* ``修改``. DiskCache删除getCacheFileByUri()方法
>* ``修改``. DiskCache.getCacheFile(Download)方法修改为getCacheFile(String)，并且没有缓存文件的话就返回null
>* ``优化``. 获取缓存文件的时候考虑其它的目录，这样就可以解决一些问题，比如在未插入SD卡之前缓存文件是放在系统空间里的，插入sd卡之后缓存目录就变成了sd卡，那么查找缓存文件的时候也要到系统缓存去看看

**decode**
>* ``新增``. 支持读取本地APK文件的图标，已安装APP的图标也可以通过其本地APK文件的方式读取其图标。另外读取apk图标时会先将apk图标存到磁盘缓存区然后从本地读
>* ``新增``. 支持解码GIF图片，因此ImageDecoder.decode(LoadRequest)方法的返回值类型从bitmap变成了Object

**SketchImageView**
>* ``新增``. setDebugMode(true)方法改名为setShowFromFlag(true)
>* ``优化``. FromFlag新增DISK_CACHE，现在就有四种了，分别是MEMORY_CACHE（绿色）、DISK_CACHE（黄色）、LOCAL（蓝色）、NETWORK（红色）
>* ``修改``. setImageFrom***()系列方法改名为display***Image()
>* ``新增``. 支持在暂停下载的时候通过手动点击下载当前图片，只需执行setClickDisplayOnPauseDownload(true)开启此功能即可
>* ``新增``. 支持失败的时候手动点击重新显示图片，setClickRedisplayOnFailed(true)开启此功能即可
>* ``修复``. 修复之前为了解决兼容RecyclerView，而取消了在onDetachedFromWindow中设置drawable为null的操作，从而导致在setImageDrawable的时候如果当前要设置的Drawable跟旧的是同一张，就会立马引用计数归零，最终导致图片被回收而引发崩溃的BUG
>* ``优化``. 采用新的方式完美兼容RecyclerView
>* ``新增``. 增加单独的DisplayOptions，支持getDisplayOptions()后单独修改属性，进一步增强了灵活性
>* ``新增``. 新增ImageShape属性，用来指定图片的类型，以便在绘制按下状态和下载进度的时候和图片的形状保持一致，达到最佳的显示效果
>* ``新增``. 集成GifImageView的功能
>* ``新增``. 新增Gif角标功能。通过setShowGifFlag(boolean)方法开启并通过setGifFlagDrawable(Drawable)设置角标图片后，当发现是GIF图片就会右下角显示指定的角标图片
>* ``新增``. 新增SketchImageViewInterface接口，将Sketch中用到的方法抽离出来，这样你也可以实现此接口来自定义一个SketchImageView
>* ``新增``. 新增onDisplay()方法，现在你可以继承SketchImageView重写onDisplay()方法，在这里设置一些在getView()方法中需要反复设置的通用属性，具体可以参考示例APP中的MyImageView

**Sketch**
>* ``修改``. "assets://"协议改为"asset://"
>* ``修改``. "file:///test.png"类型的uri改为"/test.png"，去掉了前面的"file://"
>* ``新增``. 支持读取APK文件的ICON，只需APK文件的路径即可，例如/sdcard/test.apk，如果需要显示已安装APP的图标的话就通过PackageManager拿到其APK文件路径即可
>* ``修改``. 去掉RequestFuture，fire()方法直接返回Request，这样就少创建一个对象了
>* ``优化``. 优化处理流程，当请求取消的时候及时的回收bitmap
>* ``修改``. FailureCause重命名为FailCause
>* ``新增``. 所有请求新增RequestLevel属性，可决定请求的处理深度，MEMORY表示只从内存加载；LOCAL：表示只从内存和本地加载；NETWORK：表示最终还会从网络加载
>* ``新增``. 结合RequestLevel新增暂停下载图片功能，通过Sketch.getConfiguration().setPauseDownload(boolean)设置即可
>* ``新增``. 在暂停下载功能的基础上提供移动网络下暂停下载图片功能，通过Sketch.getConfiguration().setMobileNetworkPauseDownload(boolean)开启即可
>* ``修改``. Sketch.pause()和Sketch.resume()修改为Sketch.getConfiguration().setPauseLoad(boolean)
>* ``优化``. Helper和Request完全接口化，现在你可以通过自定义Helper和Request来修改整个流程
>* ``优化``. display请求在加载之前会先从内存缓存中查找一下是否有相同ID的图片
>* ``修改``. LoadRequest和DownloadRequest的listener也在主线程执行
>* ``新增``. 集成了android-gif-drawable，支持gif图
>* ``新增``. Configuration新增setDecodeGifImage(true)属性，可全局控制是否解码GIF图片
>* ``新增``. LoadHelper和DisplayHelper新增disableDecodeGifImage()方法可对单次请求控制不解码GIF图片
>* ``新增``. LoadOptions和DisplayOptions新增setDecodeGifImage(boolean)方法可控制是否解码GIF图片
>* ``修改``. DownloadOptions、LoadO以及RequestOptions所有设置相关的方法的名字都改为了以set开头
>* ``新增``. RecycleDrawableInterface新增getMimeType()方法可查看图片类型
>* ``修改``. LoadListener和DisplayListener的onCompleted()方法新增String mimeType参数，返回图片类型
>* ``修改``. LoadListener.onCompleted()方法的第一个参数由Bitmap改为Drawable，因为可能会返回RecycleGifDrawable
>* ``修改``. 新增了一个自定义的FixedSizeBitmapDrawable来解决比例不一致的两张图片使用TransitionDrawable时变形的问题
>* ``优化``. 改善框架实现，便于使用者自定义整个流程中的每个环节
>* ``优化``. 取消Request之间的继承关系
>* ``新增``. DisplayHelper支持设置缓存ID
>* ``修改``. DrawableHolder升级为ImageHolder
>* ``修改``. 修改包名为me.xiaopan.sketch
>* ``修改``. 不再从ImageView上解析resize，只有你调用了resizeByFixedSize()才会从ImageView上解析resize
>* ``修改``. 当你使用了TransitionImageDisplay并且ImageView的布局尺寸是固定的以及ScaleType是CENTER_CROP的时候会自动开启FixedSizeBitmapDrawable的fixedSize功能，保证在使用TransitionDrawable显示图片的时候不会变形
>* ``修改``. MaxSize调整为在commit的时候检查，如果为null就设置为默认的MaxSize，默认的是屏幕宽高的1.5倍
>* ``新增``. 根据图片MimeType自动选择最合适的Bitmap.Config
>* ``新增``. 支持设置取低质量的图片
>* ``新增``. 对经过ImageProcessor处理的loadingImage、failureImage、pauseDownloadImage提供内存缓存支持，默认缓存容量为可用最大内存的十六分之一，现在你可以放心的对占位图进行各种处理了
>* ``新增``. 增加forceUseResize选项

sample app：
>* ``新增``. 在设置中增加多种开关，包括“显示下载进度”、“移动网络下不下载新图片”、“列表滑动时不加载新图片”等
>* ``新增``. 搜索页和明星个人主页使用瀑布流展示
>* ``新增``. 增加一个页面，展示读取已安装APP或本地APK文件的图标的功能。页面分两部分，分别显示已安装APP列表和扫描到的本地APK包列表
>* ``新增``. 搞一个高斯模糊的图片作为背景
>* ``新增``. 搜索的默认关键词改为gif
>* ``新增``. 本地相册页面支持显示的本地的GIF图
>* ``修改``. 本地相册页面图片改成圆角的

###1.3.0
**SpearImageView**
>* ``修复``. 兼容RecyclerView，因为在RecyclerView中View的生命周期略有变化，导致图片显示异常，现已修复
>* ``修复``. 取消了在setImageByUri()方法中的过滤请求功能，因为这里只能根据URI过滤。例如：同一个URI在同一个SpearImageView上调用setImageByUri()方法显示了两次，但是这两次显示的时候SpearImageView的宽高是不一样的，结果就是第一次的显示请求继续执行，第二次的显示请求被拒绝了。现在去掉过滤功能后统一都交给了Spear处理，结果会是第一次的显示请求被取消，第二次的显示请求继续执行。
>* ``新增``. 新增在图片表面显示进度的功能，你只需调用setEnableShowProgress(boolean)方法开启即可
>* ``优化``. debug开关不再由Spear.isDebug()控制，而是在SpearImageView中新增了一个debugMode参数来控制
>* ``新增``. 新增类似MaterialDesign的点击涟漪效果。你只需注册点击事件或调用setClickable(true)，然后调用setEnableClickRipple(true)即可
>* ``修复``. 修复了使用SpearImageView时设置了DisplayOptions、DisplayListener等参数，但最终没有通过setImageBy***()方法显示图片而是通过Spear.with(context).display(imageUrl, spearImageView)显示图片最终导致DisplayOptions、DisplayListener等参数不起作用的BUG
>* ``修改``. setImageBy***()系列方法，改名为setImageFrom***()

**Download**
>* ``优化``. 优化HttpClientImageDownloader，读取数据的时候出现异常或取消的时候主动关闭输入流，避免堵塞连接池，造成ConnectionPoolTimeoutException异常
>* ``修改``. 默认下载器改为HttpUrlConnectionImageDownloader.java，而HttpClientImageDownloader则作为备选
>* ``修改``. ImageDownloader.setTimeout()改名为setConnectTimeout()
>* ``优化``. 优化下载的实现，使其更稳定

**Cache**
>* ``删除``. 删除SoftReferenceMemoryCache.java
>* ``移动``. 移动DiskCache.java、LruDiskCache.java、LruMemoryCache.java、MemoryCache.java到cache目录下
>* ``优化``. 调整LruDiskCache的默认保留空间为100M
>* ``新增``. LruDiskCache增加maxsize功能
>* ``修复``. 修复在2.3及以下缓存RecyclingBitmapDrawable的时候忘记添加计数导致Bitmap被提前回收而引发崩溃的BUG

**Decode**
>* ``优化``. 优化了默认的inSampleSize的计算方法，增加了限制图片像素数超过目标尺寸像素的两倍，这样可以有效防止那些一边特小一边特大的图片，以特大的姿态被加载到内存中
>* ``优化``. 将计算默认maxsize的代码封装成一个方法并放到了ImageSizeCalculator.java中
>* ``修复``. 计算maxsize的时候不再考虑ImageView的getWidth()和getHeight()，这是因为当ImageView的宽高是固定的，在循环重复利用的时候从第二次循环利用开始，最终计算出来的size都将是上一次的size，显然这是个很严重的BUG。当所有的ImageView的宽高都是一样的时候看不出来这个问题，都不一样的时候问题就出来了。
>* ``优化``. 默认解码器在遇到1x1的图片时按照失败处理

**Display**
>* ``优化``. 优化了默认ImageDisplayer的实现方式
>* ``修改``. 修改ColorFadeInImageDisplayer的名字为ColorTransitionImageDisplayer；OriginalFadeInImageDisplayer的名字为TransitionImageDisplayer
>* ``修改``. 当你使用TransitionImageDisplayer作为displayer的时候会默认开启resizeByImageViewLayoutSize功能，因为不开启resizeByImageViewLayoutSize的话图片最终就会显示变形

**Execute**
>* ``优化``. 默认任务执行器的任务队列的长度由20调整为200，这是由于如果你一次性要显示大量的图片，队列长度比较小的话，后面的将会出现异常
>* ``优化``. 默认任务执行器的线程池的keepAliveTime时间由1秒改为60秒

**Process**
>* ``修复``. 计算resize的时候不再考虑ImageView的getWidth()和getHeight()，这是因为当ImageView的宽高是固定的，在循环重复利用的时候从第二次循环利用开始，最终计算出来的size都将是上一次的size，显然这是个很严重的BUG。当所有的ImageView的宽高都是一样的时候看不出来这个问题，都不一样的时候问题就出来了。
>* ``优化``. 优化了默认ImageProcessor的实现方式
>* ``优化``. 优化自带的几种图片处理器，对ScaleType支持更完善，更准确

**Request**
>* ``修改``. DisplayListener.From.LOCAL改名为DisplayListener.From.DISK

**Spear**
>* ``优化``. 将一些配置移到了Configuration.java中，debugMode的设置直接改成了静态的
>* ``新增``. 增加pause功能，你可以在列表滚动时调用pause()方法暂停加载新图片，在列表停止滚动后调用resume()方法恢复并刷新列表，通过这样的手段来提高列表滑动流畅度
>* ``修改``. image uri不再支持“file:///mnt/sdcard/image.png”，直接支持“/mnt/sdcard/image.png”
>* ``修复``. 修复了由于DisplayHelper、LoadHelper、DownloadHelper的options()方法参数为null时返回了一个null对象的BUG，这会导致使用SpearImageView时由于没有设置DisplayOptions而引起崩溃
>* ``修改``. 修改DisplayHelper中loadFailedDrawable()方法的名称为loadFailDrawable()
>* ``修复``. 修复DisplayHelper、LoadHelper、DownloadHelper中调用options()方法设置参数的时候会直接覆盖Helper中的参数的BUG，修改后的规则是如果helper中为null，且Options中的参数被设置过才会覆盖
>* ``优化``. 默认图片和失败图片使用ImageProcessor处理时支持使用DisplayHelper中的resize和scaleType
>* ``优化``. 调用display()方法显示图片时，当uri为null或空时显示loadingDrawable
>* ``优化``. display的fire方法去掉了异步线程过滤，由于display基本都是在主线程执行的过滤异步线程没有意义
>* ``修改``. 不再默认根据ImageView的Layout Size设置resize，新增resizeByImageViewLayoutSize()方法开启此功能。另外当你使用TransitionImageDisplayer作为displayer的时候会默认开启resizeByImageViewLayoutSize功能，因为不开启resizeByImageViewLayoutSize的话图片最终就会显示变形

###1.2.0
>* ``优化``. display的fire方法去掉了异步线程过滤，由于display基本都是在主线程执行的过滤异步线程没有意义
>* ``优化``. 改善了需要通过Handler在主线程执行回调以及显示的方式，以前是使用Runnable，现在时通过Message，这样就避免了创建Runnable，由于display是非常频繁的操作，因此这将会是有意义的改善
>* ``优化``. 优化了DisplayHelper的使用，以前是为每一次display都创建一个DisplayHelper，现在是只要你是按照display().fire()这样连续的使用，那么所有的display将共用一个DisplayHelper，这将会避免创建大量的DisplayHelper
>* ``优化``. ProgressListener.onUpdateProgress(long, long)改为ProgressListener.onUpdateProgress(int, int)，因为int足够用了

###1.1.3
>* ``修改``. 修改ProgressCallback的名字为ProgressListener并且各个Request.Helper中的progressCallback()方法页改名为progressListener
>* ``优化``. DisplayRequest.Helper.fire()方法不再限制只能在主线程中执行
>* ``修改``. 修改SpearImageView.setImageByDrawable()方法的名称为setImageByResource()

###1.1.2
>* ``修改``. 修改DisplayRequest.Builder、LoadRequest.Builder、DownloadRequest.Builder的名字为DisplayRequest.Helper、LoadRequest.Helper、DownloadRequest.Helper，这是因为DisplayRequest.Builder原本应有的build()方法被fire()代替了，而功能也是大不一样，所以觉得叫Builder不太合适

###1.1.1
>* ``新增``. RequestFuture增加了getName()方法用于获取请求名称
>* ``优化``. 优化了SpearImageView中onDetachedFromWindow()取消时的日志
>* ``新增``. SpearImageView的setImageUriBy***系列方法新增了返回值，返回对应的RequestFuture，方便查看请求的状态
>* ``修改``. SpearImageView的setImageByUri(Uri)方法改名为setImageByContent(Uri)

####1.1.0
>* ``新增``. ImageDownloader新增setProgressCallbackNumber(int)方法可用来控制进度回调次数
>* ``新增``. DownloadListener、LoadLinstener、DisplayListener的onCompleted()方法新增From参数，用来表示数据来自哪里
>* ``新增``.  SpearImageView新增类似Picasso的Debug功能，只需调用Spear.setDebugMode(true)开启调试模式即可开启此功能
>* ``优化``. 优化内置的几种图片处理器的resize处理规则。当原图尺寸小于resize时，之前是担心会创建一张更大的图，浪费内存，于是做法是尺寸不变，现在的做法是依然处理但是resize要根据原图尺寸重新计算，原则就是保证新的resize小于原图尺寸并且宽高比同旧的resize一样。例如原图宽高是300x225，resize宽高是400x400，那么之前的结果就是resize还是400x400，最终图片是300x225，而现在的结果是调整resize为255x255，最终图片是225x225
>* ``新增``. 支持仅根据宽或高限制图片大小，例如：maxsize为500x-1，意思就是宽最大为500，高随之缩放
>* ``优化``. 调整了DefaultRequestExecitor的创建方式，网络下载线程池最大容量由10修改为5
>* ``优化``. 调整了DisplayRequest.Helper的options()方法里应用DisplayOptions.resize的规则

####1.0.0
Spear脱胎换骨，全新出发