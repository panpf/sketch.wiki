###SketchImageView
SketchImageView用来代替ImageView，你必须使用SketchImageView才能保证图片会被正常回收

SketchImageView有以下特点：
>* 使用displayImage**系列方法即可方便的显示各种图片
>* 支持显示下载进度
>* 支持显示按下状态，长按的时候还会显示类似Android 5.0的涟漪效果
>* 支持显示图片来源，能方便的看出当前图片来自内存还是本地缓存还是刚从网络下载的
>* 支持显示GIF图标，当显示的是GIF图的时候会在右下角显示一个图标，用于提醒用户这是一张GIF图片
>* 支持当显示失败的时候点击重新显示图片
>* 支持当暂停下载的时候点击显示图片
>* onDetachedFromWindow的时候主动释放图片以及取消请求
>* 兼容RecyclerView

###开始使用SketchImageView：
#### 1.在XML中使用SketchImageView
res/layout/item_user.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<me.xiaopan.sketch.SketchImageView
    android:id="@+id/image_head"
    android:layout_width="130dp"
    android:layout_height="130dp"
  />
```

#### 2.在Activity、Fragment或Adapter中拿到SketchImageView
```java
SketchImageView sketchImageView = (SketchImageView) findVieById(R.id.image_head);
```

#### 3. 设置显示参数
当然你还可以设置一些参数，如下：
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
// 设置使用BitmapFactory解码GIF图，通常在列表中不需要显示GIF图，只需要显示第一帧即可，使用BitmapFactory即可满足这样的需求
displayOptions.setDecodeGifImage(false);
// 尝试返回低质量的图片
displayOptions.setImagesOfLowQuality(true);
    
SketchImageView sketchImageView = ...;    
sketchImageView.setDisplayOptions(displayOptions);
```

Sketch提供了对多个DisplayOptions的存储和管理，你可以定义一个共用的DisplayOptions，通过Sketch.put(Enum<?>, RequestOptions) 存储起来，然后在需要用的时候调用sketchImageView.setDisplayOptions<Enum<?>>即可方便设置，详细请[点击查看](https://github.com/xiaopansky/Spear/wiki/RequestOptions)

另外在使用共用DisplayOptions的时候如果你还需要修改个别参数，但又不想影响共用的DisplayOptions的话，你可以在setDisplayOptions(Enum<?>)后直接调用getDisplayOptions()方法获取DisplayOptions然后直接设置相关属性即可，如下：
```java
sketchImageView.setDisplayOptions(OptoinsType.HEAD);
sketchImageView.getDisplayOptions().setDecodeGifImage(true);
```
这是因为每个SketchImageView都有一个私有的DisplayOptions，你调用setDisplayOptions()方法设置一个DisplayOptions的时候，实际上是拷贝属性到私有的DisplayOptions中，调用getDisplayOptions()方法返回的是私有的DisplayOptions

####  4.设置监听显示过程
你还可以监听显示的过程：
```java
sketchImageView.setDisplayListener(new DisplayListener() {
    @Override
    public void onStarted() {
        Log.i("displayListener", "开始");
    }

    @Override
    public void onCompleted(ImageFrom imageFrom, String mimeType) {
        Log.i("displayListener", "完成");
    }

    @Override
    public void onFailed(FailCause failCause) {
        Log.i("displayListener", "失败");
    }

    @Override
    public void onCanceled(CancelCause cancelCause) {
        Log.i("displayListener", "取消");
    }
});
```

####4. 设置监听下载进度
除了监听过程之外，你还可以监听下载进度：
```java
sketchImageView.setProgressListener(new ProgressListener() {
    @Override
    public void onUpdateProgress(int totalLength, int completedLength) {
        progressBar.setProgress(completedLength);
        Log.i("progressListener", "文件总大小："+totalLength+"; 已完成："+comletedLength);
    }
});
```
另外SketchImageView提供了一个简易版的显示进度的功能，你只需调用如下代码开启即可
```java
sketchImageView.setShowDownloadProgress(true);
```
使用此功能的好处是你无需在SketchImageView的上面再放一个ProgressBar，可减少View对象的数量，特别是对于有多张图片的时候，效果十分明显。

####5. 设置显示按下状态
SketchImageView支持点击的时候在图片上面显示一层黑色半透明层，表示按下状态，长按的时候还会有类似Android5.0的涟漪效果
```java
// 你需要先开启点击事件
sketchImageView.setOnClickListener(...);

// 然后开启按下状态
sketchImageView.setShowPressedStatus(true);
```
开启按下状态后你就不需要再在SketchImageView的上方放一个View来模拟这种效果了，这样就减少的View的数量，特别是对于有多张图片的时候，效果十分明显。

#### 6.设置GIF图标识
Sketch支持解码GIF图，因此SketchImageView在发现显示的是GIF图的时候可以在SketchImageView的右下角显示一个图标，以告诉用户这是一张GIF图，如下：
```java
sketchImageView.setGifFlagDrawable(R.drawable.ic_gif);
```
![gif](https://github.com/xiaopansky/Sketch/raw/master/docs/ic_gif.png)

####7. 设置显示图片来源
SketchImageView还支持显示图片来源，如下：
```
sketchImageView.setShowFromFlag(true);
```
开启此功能后会在SketchImageView的左上角显示一个纯色的三角形，根据三角形的颜色你就可以知道图片是从哪里来的。
>* 绿色表示是从内存缓存中加载的；
>* 蓝色标识是本地图片；
>* 黄色表示是从本地缓存加载的；
>* 红色表示是刚刚从网络读下载的。

![sample](https://github.com/xiaopansky/Spear/raw/master/docs/sampe_debug_mode.jpeg)

#### 8. 最后调用display***Image()系列方法显示图片
```java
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