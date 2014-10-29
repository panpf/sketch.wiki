Spear提供了SpearImageView来代替ImageView，使用SpearImageView有以下好处：

>* 使用setImageBy**系列方法显示图片更方便；
>* 在onDetachedFromWindow的时候主动释放图片;
>* 当你调用Separ.setDebugMode(true)开启了调试模式的时候，SpearImageView会在左上角显示一个三角形色块标示当前是从哪里加载的，绿色表示是从内存缓存中加载的；黄色表示是从本地加载的（含本地图片和本地缓存图片）；红色表示是从网络读取的

``总之强烈建议使用SpearImageView``

####1.使用SpearImageView显示图片

**Image from http or https**
```java
SpearImageView spearImageView = ...;
spearImageView.setImageByUri("http://www.huabian.com/uploadfile/2013/1222/20131222054754556.jpg");
```

**Image from file**
```java
SpearImageView spearImageView = ...;
spearImageView.setImageByUri("file:///mnt/sfs.png");
```
or
```java
SpearImageView spearImageView = ...;
spearImageView.setImageByFile(new File("/mnt/sfs.png"));
```
        
**Image from content provider**
```java
SpearImageView spearImageView = ...;
Uri uri = ...;
spearImageView.setImageByContent("content://media/external/audio/albumart/13");
```
or
```java
SpearImageView spearImageView = ...;
Uri uri = ...;
spearImageView.setImageByUri(uri);
```
        
**Image from drawable resource**
```java
SpearImageView spearImageView = ...;
spearImageView.setImageByUri("drawable://"+R.drawable.ic_launcher);
```
or
```java
SpearImageView spearImageView = ...;
spearImageView.setImageByResource(R.drawable.ic_launcher);
```
        
**Image from assets**
```java
SpearImageView spearImageView = ...;
spearImageView.setImageByUri("assets://test.png");
```
or
```java
SpearImageView spearImageView = ...;
spearImageView.setImageByAssets("test.png");
```

####2.设置显示参数
```java
DisplayOptions displayOptions = new DisplayOptions(getBaseContext())
    .loadingDrawable(R.drawable.image_loading)    // 设置正在加载的时候显示的图片
    .loadFailedDrawable(R.drawable.image_load_fail)   // 设置当加载失败的时候显示的图片
    .disableDiskCache() // 禁用磁盘缓存
    .disableMemoryCache()   // 禁用内存缓存
    .diskCachePeriodOfValidity(60 * 1000) // 设置磁盘缓存有效期，单位毫秒，默认为0（永久有效）
    .maxsize(1000, 800) // 设置最大尺寸，用来解码Bitmap时计算inSampleSize，防止加载过大的图片到内存中，默认为当前屏幕的1.5倍
    .resize(300, 300)   // 重新定义图片宽高，将原始图片加载到内存中之后会使用ImageProcessor根据原始图片创建一张新的300x300的图片，如果ImageView的宽高是固定的，那么就会使用ImageView的宽高作为resize
    .displayer(new OriginalFadeInImageDisplayer())  // 设置图片显示器，在最后一步会使用ImageDisplayer来显示图片
    .processor(new CircleImageProcessor())  // 设置图片处理器
    .scaleType(ImageView.ScaleType.FIT_START);   // 设置图片显示模式，在使用ImageProcessor处理图片的时候会用到此参数，默认为ImageView的ScaleType
    
SpearImageView spearImageView = ...;
spearImageView.setOptions(dislayOptions);
```
or
```java
SpearImageView spearImageView = ...;
spearImageView.setOptions(DisplayOptionsType.NORMAL);
```

####3.设置监听器
```java
SpearImageView spearImageView = ...;
spearImageView.setDisplayListener(new DisplayListener() {
    @Override
    public void onStarted() {

    }

    @Override
    public void onCompleted(String uri, ImageView imageView, BitmapDrawable drawable) {

    }

    @Override
    public void onFailed(FailureCause failureCause) {

    }

    @Override
    public void onCanceled() {

    }
});
spearImageView.setProgressListener(new ProgressListener() {
    @Override
    public void onUpdateProgress(long totalLength, long completedLength) {

    }
});
```