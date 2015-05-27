SketchImageView用来代替ImageView，你必须使用SketchImageView才能保证图片会被正常回收

SketchImageView有以下特点：
>* 使用displayImage**系列方法即可方便的显示各种图片
>* 支持显示下载进度
>* 支持按下涟漪效果，长按的时候会显示类似Android 5.0的涟漪效果
>* 支持显示图片来源，能方便的看出当前图片来自内存还是本地缓存还是刚从网络下载的
>* 支持显示GIF图标，当显示的是GIF图的时候支持在右下角显示一个给定的标识图，用于提醒用户这是一张GIF图片
>* 支持当显示失败的时候点击重新显示图片
>* 支持当暂停下载的时候点击显示图片
>* onDetachedFromWindow的时候主动释放图片以及取消请求
>* 兼容RecyclerView

示例：
```java
SketchImageView sketchImageView = ...;

// display from image network
sketchImageView.displayImage("http://b.zol-img.com.cn/desk/bizhi/image/4/1366x768/1387347695254.jpg");

// display image from SDCard
sketchImageView.displayImage("/sdcard/sample.png");

// display apk icon from SDCard
sketchImageView.displayImage("/sdcard/google_play.apk");

// display resource drawable
sketchImageView.displayResourceImage(R.drawable.sample);

// display image from asset 
sketchImageView.displayAssetImage("sample.jpg");

// display image from URI
Uri uri = ...;
sketchImageView.displayURIImage(uri);
```

####设置相关参数
```java
DisplayOptions displayOptions = new DisplayOptions();
// 设置正在加载的时候显示的图片
displayOptions.setLoadingImage(R.drawable.image_loading);
// 设置当加载失败的时候显示的图片
displayOptions.setFailureImage(R.drawable.image_load_fail);
// 设置当暂停下载的时候显示的图片
displayOptions.setPauseDownloadImage(R.drawable.image_load_fail);
// 禁用磁盘缓存
displayOptions.setEnableDiskCache(false);
// 禁用内存缓存
displayOptions.setEnableMemoryCache(false);
// 设置最大尺寸，用来解码Bitmap时计算inSampleSize，防止加载过大的图片到内存中，默认会先尝试用SketchImageView的layout size作为maxSize，否则会用当前屏幕宽高的1.5倍作为maxSize
displayOptions.setMaxSize(1000, 1000);
// 裁剪图片，将原始图片加载到内存中之后会根据resize进行裁剪。当图片加载到内存之后的尺寸小于resize的时候，如果两者比例一样就不裁剪了直接返回，否则以实际宽高为基准，调整实际图片的比例同resize保持一致
displayOptions.setResize(300, 300);
// 使用SketchImageView的layout size作为resize
displayOptions.setResizeByImageViewLayoutSize();
// 设置图片显示器，在最后一步会使用ImageDisplayer来显示图片。如果你使用了TransitionImageDisplayer并且SketchImageView的layout size是固定的并且ScaleType是CENTER_CROP的话，就会自动使用FixedSizeBitmapDrawable的FixesSize功能，让占位图和实际图片的比例保持一致，这样可以保证最终显示效果不变形
displayOptions.setImageDisplayer(new TransitionImageDisplayer());
// 设置图片处理器
displayOptions.setImageProcessor(new CircleImageProcessor());
// 设置使用BitmapFactory解码GIF图
displayOptions.setDecodeGifImage(false);
// 尝试返回低质量的图片
displayOptions.setImagesOfLowQuality(true);
    
SketchImageView sketchImageView = ...;    
sketchImageView.setDisplayOptions(displayOptions);
```

####3. 监听过程
```java
spearImageView.setDisplayListener(new DisplayListener() {
    @Override
    public void onStarted() {
        Log.i("displayListener", "开始");
    }

    @Override
    public void onCompleted(String uri, ImageView imageView, BitmapDrawable drawable) {
        Log.i("displayListener", "完成");
    }

    @Override
    public void onFailed(FailureCause failureCause) {
        Log.i("displayListener", "失败");
    }

    @Override
    public void onCanceled() {
        Log.i("displayListener", "取消");
    }
});
```

####4. 监听进度
```java
spearImageView.setProgressListener(new ProgressListener() {
    @Override
    public void onUpdateProgress(int totalLength, int completedLength) {
        progressBar.setProgress(completedLength);
        Log.i("progressListener", "文件总大小："+totalLength+"; 已完成："+comletedLength);
    }
});
```

另外SpearImageView提供了一个简易版的显示进度的功能，你只需调用如下代码开启即
```java
spearImageView.setEnableShowProgress(true);
```
使用此功能的好处是你无需在SpearImageView的上面再放一个ProgressBar，可减少View对象的数量，特别是对于有多张图片的时候，效果十分明显。

####5. 显示点击涟漪效果
SpearImageView支持点击的时候在图片上面显示涟漪效果
```java
// 你需要先开启点击事件
spearImageView.setOnClickListener(new View.OnClickListener(){
    @Override
    public void onClick(View v){
        
    }
});

// 然后开启点击涟漪效果
spearImageView.setEnableClickRipple(true);

// 默认涟漪效果的颜色是黑色半透明，你还可以通过setClickRipple(int)方法来修改涟漪效果的颜色
```

####6. 开启调试模式
SpearImageView还支持调试模式
```
spearImageView.setDebugMode(true);
```
开启调试模式后会在SpearImageView的左上角显示一个三角形标识，根据三角形的颜色你就可以知道图片是从哪里来的。
>* 绿色表示是从内存缓存中加载的；
>* 黄色表示是从本地加载的（含本地图片和本地缓存图片）
>* 红色表示是刚刚从网络读取的

![sample](https://github.com/xiaopansky/Spear/raw/master/docs/sampe_debug_mode.jpeg)

####5. 最后设置图片uri
```java
// from http or https
spearImageView.setImageFromUri("http://www.huabian.com/uploadfile/2013/1222/20131222054754556.jpg");

// from local file
spearImageView.setImageFromUri("/mnt/sfs.png");
// or
spearImageView.setImageFromFile(new File("/mnt/sfs.png"));
        
// from content provider
spearImageView.setImageFromUri("content://media/external/audio/albumart/13");
// or
Uri uri = ...;
spearImageView.setImageFromContent(uri);
        
// from drawable resource
spearImageView.setImageFromUri("drawable://"+R.drawable.ic_launcher);
// or
spearImageView.setImageFromResource(R.drawable.ic_launcher);
        
// from assets
spearImageView.setImageFromUri("assets://test.png");
// or
spearImageView.setImageFromAssets("test.png");
```

#####使用共用DisplayOptions的时候单独设置个别参数
如果你的DisplayOptions是多个SpearImageView共用的，你在调用setDisplayOptions(DisplayOptions)设置了DisplayOptions后还想修改个别参数，但又不想影响共用的DisplayOptions。那么这时候你可以通过Spear.with(context).display(uri, spearImageView).fire()方式来设置uri，这样一来你就可以在fire()方法之前设置一些参数，这样便可方便的解决此问题，例如：
```java
DisplayOptions displayOptions = ...;
spearImageView.setDisplayOptions(displayOptions);
spearImageView.setDisplayListener(...);
Spaer.with(context)
    .display("http://baidu.com/sample.png", spearImageView)
    .loadingDrawable(R.drawable.ic_laoding)
    .disableMemoryCache()
    .fire();
```

这样使用的时候你在SpearImageView上设置的DisplayOptions和DisplayListener都依然生效，你无需担心这点儿