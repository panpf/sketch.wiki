####Spear支持对``开始``、``完成``、``失败``、``取消``以及``进度``的监听，例如：
```java
String uri = "http://b.zol-img.com.cn/desk/bizhi/image/4/1366x768/1387347695254.jpg";
Spear.with(getBaseContext())
    .display(uri, imageView)
    .listener(new DisplayListener() {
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
    })
    .progressCallback(new ProgressCallback() {  // 设置进度监听器
        @Override
        public void onUpdateProgress(long totalLength, long completedLength) {

        }
    })
    .fire();
```

有以下几点需要注意：
>* 由于大多数情况下我们不需要监听进度并且Display时监听回调需要在主线程中执行，所以为了避免浪费效率，Spear将进度监听独立了出来，这样一来只有你设置了ProgressCallback，Spear才会处理进度回调；
>* 只有通过Spear.display()设置的监听才会通过Handler在主线程中执行，而Spear.load()和Spear.download()则是在非主线程中执行。

####使用SpearImageView时设置监听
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
spearImageView.setProgressCallback(new ProgressCallback() {
    @Override
    public void onUpdateProgress(long totalLength, long completedLength) {

    }
});
spearImageView.setImageByUri("http://b.zol-img.com.cn/desk/bizhi/image/4/1366x768/1387347695254.jpg");
```