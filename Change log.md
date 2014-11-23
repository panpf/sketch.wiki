###1.2.1
**SpearImageView**
>* ``修复``. 取消了在onDetachedFromWindow()方法中执行setImageDrawable(null)将图片设置为空白的功能，事实证明这样做会在RecyclerView中导致图片显示空白
>* ``修复``. 取消了在onDetachedFromWindow()方法中主动取消请求的功能，事实证明这样做在RecyclerView中会出现错误取消，导致图片显示异常的BUG
>* ``修复``. 修复使用SpearImageView时，没有设置DisplayOptions导致的崩溃问题
>* ``修复``. 取消了在setImageByUri()方法中的过滤请求功能，因为这里只能根据URI过滤。例如：同一个URI在同一个SpearImageView上调用setImageByUri()方法显示了两次，但是这两次显示的时候SpearImageView的宽高是不一样的，结果就是第一次的显示请求继续执行，第二次的显示请求被拒绝了。现在去掉过滤功能后统一都交给了Spear处理，结果会是第一次的显示请求被取消，第二次的显示请求继续执行。

由于在RecyclerView中View的生命周期不同于ListView，导致了之前在SpearImageView的onDetachedFromWindow()方法中做的操作引起了一些BUG，现已全部去掉。其实之前这么做只是图个心里安慰，完全就是画蛇添足。现在去掉之后也不会对图片的显示有任何的不良影响，大可放心使用。

**Display**
>* ``优化``. 优化默认的动画的执行时间，从400毫秒改为300毫秒

**Task Execute**
>* ``优化``. 默认任务执行器的队列长度由20调整为200，这是由于如果你一次性要显示大量的图片，队列长度比较小的话，后面的将会出现异常

**Image Size**
>* ``修复``. display时计算maxsize和resize的时候不再考虑real width和real height。这是因为当ImageView的宽高是固定的，在循环重复利用的时候从第二次循环利用开始，最终计算出来的size都将是上一次的size，显然这是个很严重的BUG。当所有的ImageView的宽高都是一样的时候看不出来这个问题，都不一样的时候问题就出来了。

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