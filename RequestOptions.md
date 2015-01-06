ReuqestOptions是一个属性集，用来定义属性模板，这样在使用的时候可以批量设置属性。

RequestOptions分为以下三种
>* DisplayOptions：用于DisplayHelper和SpearImageView
>* LoadOptions：用于LoadHelper
>* DownloadOptions：用于DownloadHelper

继承关系如下：
DisplayOptions `extends` LoadOptions `extends` DownloadOptions

接下来我们就以DisplayOptions为例（LoadHelper和DownloadHelper只需照葫芦画瓢即可）

####1.定义DisplayOptions
```java
DisplayOptions displayOptions = new DisplayOptions(getBaseContext())
    // 设置正在加载的时候显示的图片
    .loadingDrawable(R.drawable.image_loading)    
    // 设置当加载失败的时候显示的图片
    .loadFailedDrawable(R.drawable.image_load_fail)   
    // 禁用磁盘缓存
    .disableDiskCache() 
    // 禁用内存缓存
    .disableMemoryCache()   
    // 设置磁盘缓存有效期，单位毫秒，默认为0（永久有效）
    .diskCacheTimeout(60 * 1000) 
    // 设置最大尺寸，用来解码Bitmap时计算inSampleSize，防止加载过大的图片到内存中，默认为当前屏幕的1.5倍
    .maxsize(1000, 800) 
    // 裁剪图片，将原始图片加载到内存中之后会使用ImageProcessor根据原始图片创建一张新的300x300的图片
    .resize(300, 300)   
    // 使用ImageView的layout size裁剪图片
    .resizeByImageViewLayoutSize()
    // 设置图片显示器，在最后一步会使用ImageDisplayer来显示图片
    .displayer(new OriginalFadeInImageDisplayer())  
    // 设置图片处理器
    .processor(new CircleImageProcessor())  
    // 设置图片显示模式，在使用ImageProcessor创建新图片的时候会用到此参数，默认为ImageView的ScaleType
    .scaleType(ImageView.ScaleType.FIT_START);   
```

**默认配置**

DownloadOptions的默认配置是：
>* 开启硬盘缓存
>* 磁盘缓存永久有效

LoadOptions除继承自DownloadOptions之外的默认配置是：
>* Maxsize为当前设备屏幕的1.5倍

DisplayOptions除继承自LoadOptions之外的默认配置是：
>* 开启内存缓存
>* ImageDisplayer为DefaultImageDisplayer（无任何动画效果）

####2.使用DisplayOptions：
使用SpearImageView的时候：
```java
SpearImageView spearImageView = ...;
spearImageView.setDisplayOptions(displayOptions);
spearImageView.setImageByUri("http://b.zol-img.com.cn/desk/bizhi/image/4/1366x768/1387347695254.jpg");
```

使用ImageView的时候
```java
String uri = "http://b.zol-img.com.cn/desk/bizhi/image/4/1366x768/1387347695254.jpg";
Spear.with(context).display(uri, imageView).options(displayOptions).fire();
```

**注意：**

>* 当你调用DisplayHelper.options(DisplayOptions)方法批量设置参数的时候实际上是用DisplayOptionsOptions中的参数覆盖DisplayOptionsHelper中的参数，在覆盖的时候有一个原则（maxsize除外），同一个参数在DisplayHelper中已经被设置过了就不再考虑DisplayOptions中对应的参数了

>* maxsize参数之所以特殊是因为DisplayHelper会先根据ImageView的宽高计算出maxsize，之后你在调用options()方法设置DisplayOptions的时候DisplayHelper会通过ImageSizeCalculator.compareMaxsize()方法比较看谁比较小，谁小用谁。

####3.管理多个RequestOptions
当你有多个RequestOptions的时候你要怎么去管理并方便的使用呢？

最简单的办法就是你用一个静态的全局可访问的Map来保存，然后在用的时候从Map中。

Spear考虑到有这种需求于是就提供了一个这样的实现，稍微有些特别的是Key不是String而是Enum

**下面来看一个示例**
首先你需要定义一个枚举类来作为ReuqestOptions的Key，例如：
```java
public enum DisplayOptionsType {
	/**
	 * ListView用的
	 */
	LIST_VIEW, 
	
	/**
	 * GridView用的
	 */
	GRID_VIEW, 
	
	/**
	 * Gallery用的
	 */
	GALLERY, 
	
	/**
	 * ViewPager用的
	 */
	VIEW_PAGER,
}
```

然后在Application中定义多个DisplayOptions，并通过Spear.putOptions(Enum<?>, Options)方法保存RequestOptions，例如：
```java
public class MyApplication extends Application {
	@Override
	public void onCreate() {
		super.onCreate();
        Spear.putOptions(
            DisplayOptionsType.GRID_VIEW, 
            new DisplayOptions(getBaseContext())
                .loadingDrawable(R.drawable.image_loading, true)
                .loadFailedDrawable(R.drawable.image_load_fail, true)
                .displayer(new OriginalFadeInImageDisplayer())
                .processor(new CutImageProcessor())
        );
        
        Spear.putOptions(
            DisplayOptionsType.VIEW_PAGER, 
            new DisplayOptions(getBaseContext())
                .loadFailedDrawable(R.drawable.image_load_fail, true)
                .displayer(new Zoom InImageDisplayer(new OvershootInterpolator()))
                .processor(new ReflectionImageProcessor())
        );
        
        Spear.putOptions(
            DisplayOptionsType.LIST_VIEW, 
            new DisplayOptions(getBaseContext())
                .loadingDrawable(R.drawable.image_loading, true)
                .loadFailedDrawable(R.drawable.image_load_fail, true)
                .displayer(new ZoomOutImageDisplayer(new OvershootInterpolator()))
                .processor(new CircleImageProcessor())
        );
        
        Spear.putOptions(
            DisplayOptionsType.GALLERY, 
            new DisplayOptions(getBaseContext())
                .loadingDrawable(R.drawable.image_loading, true)
                .loadFailedDrawable(R.drawable.image_load_fail, true)
                .processor(new RoundedCornerImageProcessor())
        );
    }
}
```

最后在使用的时候就可以直接传入DisplayOptionsType即可，所有的options()方法都提供了options(Enum)重载函数，例如：
```java
SpearImageView spearImageView = ...;
spearImageView.setDisplayOptions(DisplayOptionsType.GALLERY);
spearImageView.setImageByUri("http://b.zol-img.com.cn/desk/bizhi/image/4/1366x768/1387347695254.jpg");
```