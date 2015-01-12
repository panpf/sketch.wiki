如果出于某些原因你不能使用SpearImageView代替ImageView，那么Spewar同样支持直接使用ImageView

**如果你的APP需要兼容Android2.3及以下，那么你必须要使用SpearImageView才能保证顺利回收Bitmap**

####1. 通过Spear.display()方法拿到DisplayHelper
```java
String imageUri = "http://b.zol-img.com.cn/desk/bizhi/image/4/1366x768/1387347695254.jpg";
ImageView imageView = ...;
DisplayHelper displayHelper = Spear.with(getBaseContext()).display(imageUri, imageView);
```    

####2. 设置相关参数
```java
// 设置正在加载的时候显示的图片
displayHelper.loadingDrawable(R.drawable.image_loading)
// 设置当加载失败的时候显示的图片
.loadFailDrawable(R.drawable.image_load_fail)
// 禁用磁盘缓存
.disableDiskCache()
// 禁用内存缓存
.disableMemoryCache()
// 设置最大尺寸，用来解码Bitmap时计算inSampleSize，防止加载过大的图片到内存中，默认为当前屏幕的1.5倍
.maxsize(1000, 800)
// 裁剪图片，将原始图片加载到内存中之后会根据resize进行裁剪。resize()和resizeByImageViewLayoutSize()二选一
.resize(300, 300)
// 使用ImageView的layout size裁剪图片。resize()和resizeByImageViewLayoutSize()二选一
.resizeByImageViewLayoutSize()
// 设置图片显示器，在最后一步会使用ImageDisplayer来显示图片，如果你使用了OriginalFadeInImageDisplayer那么就会自动开启resizeByImageViewLayoutSize()
.displayer(new TransitionImageDisplayer())
// 设置图片处理器
.processor(new CircleImageProcessor())
// 设置图片显示模式，在使用ImageProcessor创建新图片的时候会用到此参数，默认为ImageView的ScaleType
.scaleType(ImageView.ScaleType.FIT_START);
```
以上参数全是可选的

####3. 设置过程监听器
```java
displayHelper.listener(new DisplayListener() {   // 设置监听器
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
```

####4. 监听进度
```java
displayHelper.progressListener(new ProgressListener() {  // 设置进度监听器
    @Override
    public void onUpdateProgress(int totalLength, int completedLength) {
        
    }
})
```

####5. 最后调用fire()方法开始加载图片
```java
displayHelper.fire();
```