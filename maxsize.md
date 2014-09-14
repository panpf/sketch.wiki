###用途
maxsize用来防止加载过大的图片到内存中，已达到节省内存的目的

###背景
我们在移动端显示图片的时候都需要面对加载大尺寸图片的问题
目前主流的Android旗舰机内存一般在2G左右，而APP最多可用内存为200M左右
现在手机都是800万像素的，随便拍一张照片都是3264x1840的，那么加载到内存中就需要3264x1840x4/1024/1024=22M，照这么看加载9张3264x1840的图片内存就耗完了，显然我们不能这样搞

###何时使用
Spear会在调用ImageDecoder读取图片的时候根据maxsize计算出合适的inSampleSize，然后再读取图片

###关于inSampleSize
BitmapFactory提供了一个Options来配置读取图片的相关选项，其中一个参数就是inSampleSize，其作用是设置缩放倍数。

例如：
    原图尺寸3264x1840
    inSampleSize=2
那么最终读到内存的图片的尺寸就是1632x920，宽高都缩小了2倍，其所占内存从23M缩小到1632x920x4/1024/1024=5.7M，缩小了4倍。

###使用maxsize
####缺省值
在使用load()方法加载图片的时候maxsize的缺省值是当前设备屏幕的1.5倍，如下：
```java
public Builder(Spear spear, String uri) {
    this.spear = spear;
    this.uri = uri;
    DisplayMetrics displayMetrics = spear.getContext().getResources().getDisplayMetrics();
    this.maxsize = new ImageSize((int) (displayMetrics.widthPixels*1.5f), (int) (displayMetrics.heightPixels*1.5f));
}
```
在使用display()方法显示图片的时候Spear就会先根据ImageView的固定宽高和最大宽高来计算maxsize，如果这两个条件都不满足就会使用当前屏幕宽高的1.5倍来作为maxsize，如下：
```java
public Builder(Spear spear, String uri, ImageView imageView) {
    this.spear = spear;
    this.uri = uri;
    this.imageView = imageView;

    if(imageView != null){
        // 根据ImageView的宽高计算maxsize
        this.maxsize = spear.getImageSizeCalculator().calculateImageMaxsize(imageView);

        // 如果根据ImageView没有计算出合适的maxsize，就以当前设备屏幕的1.5倍作为maxsize
        if(this.maxsize == null){
            DisplayMetrics displayMetrics = spear.getContext().getResources().getDisplayMetrics();
            this.maxsize = new ImageSize((int) (displayMetrics.widthPixels*1.5f), (int) (displayMetrics.heightPixels*1.5f));
        }

        ...
    }
}
```

####使用
因此不管是使用load()还是display()你不需要主动设置maxsize，Spear会自动帮你搞定，例如：
```java
Spear.with(context).display(R.drawable.ic_launcher).fire();
```
这样的好处就是如果你的ImageView的宽高单位是dp，那么在不同dpi的设备上宽高就会有所不同，而Spear就会根据不同的宽高计算出不同的maxsize，然后就能读取出合适尺寸的图片，这样既在低dpi设备上保证了较少的内存消耗，又在高dpi设备上保证了较好的显示效果

另外你想``强制修改maxsize``的话只需在fire()之前调用maxsize()方法修改即可，例如：
```java
Spear.with(context).display(R.drawable.ic_launcher).maxsize(300, 300).fire();
```

###自定义maxsize计算规则
如果你对现有的maxsize计算规则不满意，那么你可以自定义maxsize计算规则

Spear提供了ImageSizeCalculator接口来支持自定义maxsize计算规则

首先你需要继承DefaultImageSizeCalculator类并重写calculateImageMaxsize()方法

然后调用Spear.setImageSizeCalculator(ImageSizeCalculator)方法来设置使用你自定义的ImageSizeCalculator即可