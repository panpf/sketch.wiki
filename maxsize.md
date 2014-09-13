####背景
我们在移动端显示图片的时候都需要面对加载大尺寸图片的问题
目前主流的Android旗舰机内存一般在2G左右，而APP最多可用内存为200M左右
现在手机都是800万像素的，随便拍一张照片都是3264x1840的，那么加载到内存中就需要3264x1840x4/1024/1024=22M，照这么看加载9张3264x1840的图片内存就耗完了，显然我们不能这样搞

####关于maxsize
Spear提供的maxsize就是专门解决这个问题的，ImageDecoder会在读取图片的时候根据maxsize计算出合适的inSampleSize，然后再加载图片，这样就可以加载比较小的图片到内存中，达到防止加载过大图片到内存的目的。

####关于inSampleSize
BitmapFactory提供了一个Options来配置读取图片的相关选项，其中一个参数就是inSampleSize，其作用是设置缩放倍数。

例如：
    原图尺寸3264x1840
    inSampleSize=2
那么最终读到内存的图片的尺寸就是1632x920，宽高都缩小了2倍，其所占内存从23M缩小到1632x920x4/1024/1024=5.7M，缩小了4倍。

####使用maxsize
maxsize的缺省值是当前设备屏幕的1.5倍，你还可以通过DisplayOptions、LoadOptions、DisplayRequest.Builder、LoadRequest.Builder等类的maxsize()方法设置

值得注意的是使用display()显示图片的时候Spear会根据ImageView的宽高结合已有的maxsize来计算新的maxsize，规则就是如果ImageView设置了固定的宽高并且比已有的maxsize小就使用ImageView的宽高来作为新的maxsize，

这样的好处就是如果你的ImageView的宽高单位是dp，那么在不同dpi的设备上宽高就会有所不同，而Spear就会根据不同的宽高读取合适尺寸的图片，这样既在低dpi设备上保证了较少的内存消耗，又在高dpi设备上保证了较好的显示效果

####自定义maxsize计算规则
如果你对现有的maxsize计算规则不满意，那么你可以自定义maxsize计算规则

Spear提供了ImageSizeCalculator接口来支持自定义maxsize计算规则

首先你需要继承DefaultImageSizeCalculator类并重写calculateImageMaxsize()方法

然后调用Spear.setImageSizeCalculator(ImageSizeCalculator)方法来设置使用你自定义的ImageSizeCalculator即可