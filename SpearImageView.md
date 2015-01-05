SpearImageView是用来代替ImageView的

**如果你的APP需要兼容Android2.3及以下，那么你必须要使用SpearImageView才能保证顺利回收Bitmap**

SpearImageView有以下特点：
>* 使用setImageBy**系列方法显示图片更方便
>* 支持显示下载进度
>* 支持点击脉波效果
>* 支持调试模式，能方便的看出当前图片来自哪里
>* 兼容RecyclerView

`总之强烈建议使用SpearImageView`

###使用SpearImageView显示图片
```java
SpearImageView spearImageView = ...;
```

####设置显示选项
```java
DisplayOptions displayOptions = ...;
spearImageView.setDisplayOptions(displayOptions);
```

####监听过程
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

####监听进度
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

####显示点击涟漪效果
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

####开启调试模式
SpearImageView还支持调试模式
```
spearImageView.setDebugMode(true);
```
开启调试模式后会在SpearImageView的左上角显示一个三角形标识，根据三角形的颜色你就可以知道图片是从哪里来的。
>* 绿色表示是从内存缓存中加载的；
>* 黄色表示是从本地加载的（含本地图片和本地缓存图片）
>* 红色表示是刚刚从网络读取的

![sample](https://github.com/xiaopansky/Spear/raw/master/docs/sample_debug_mode.jpeg)

####最后设置图片uri
```java
// from http or https
spearImageView.setImageByUri("http://www.huabian.com/uploadfile/2013/1222/20131222054754556.jpg");

// from local file
spearImageView.setImageByUri("file:///mnt/sfs.png");
// or
spearImageView.setImageByFile(new File("/mnt/sfs.png"));
        
// from content provider
spearImageView.setImageByContent("content://media/external/audio/albumart/13");
// or
Uri uri = ...;
spearImageView.setImageByUri(uri);
        
// from drawable resource
spearImageView.setImageByUri("drawable://"+R.drawable.ic_launcher);
// or
spearImageView.setImageByResource(R.drawable.ic_launcher);
        
// from assets
spearImageView.setImageByUri("assets://test.png");
// or
spearImageView.setImageByAssets("test.png");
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