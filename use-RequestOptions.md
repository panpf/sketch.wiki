####3.使用DisplayOptions自定义显示选项
```java
DisplayOptions displayOptions = new DisplayOptions(getBaseContext())
.setEmptyUriDrawable(R.drawable.image_failure)    //设置当uri为空时显示的图片
.setLoadingDrawable(R.drawable.image_displaying)	//设置默认图片
.setLoadFailDrawable(R.drawable.image_failure)	//设置当加载失败时显示的图片
.setEnableMemoryCache(true)	//开启内存缓存，开启后会采用Lru算法将Bitmap缓存在内存中，以便重复利用
.setEnableDiskCache(true)	//开启硬盘缓存，开启后会先将图片下载到本地，然后再加载到内存中
.setEnableProgressCallback(true) // 开启进度回调功能
.setDiskCachePeriodOfValidity(1000 * 60 * 60 * 24)	//设置硬盘缓存有效期为24小时，24小时过后将重新下载图片
.setDecodeMaxSize(new ImageSize(720, 1280))	// 设置解码最大尺寸，在解码图片的时候会根据DecodeMaxSize来计算inSampleSize，防止加载到内存中的图片的尺寸过大，默认值为当前设备屏幕的尺寸
.setProcessSize(new ImageSize(400, 400))   // 设置处理尺寸，你可以通过此参数并配合BitmapProcessor指定最终显示到ImageView上的Bitmap的尺寸，一般情况下使用display()方法的时候不需要设置此参数，因为display()方法会根据ImageView的宽高来自动计算出一个合适的ProcessSize，前提条件是你需要在布局中明确指定ImageView的宽高，不能用match_parent或wrap_content
.setMaxRetryCount(2)	//设置最大重试次数，当连接超时时会再次尝试下载
.setProcessor(new ReflectionBitmapProcessor())	//设置Bitmap处理器，当图片从本地读取内存中后会使用BitmapProcessor将图片处理一下，你可以通过BitmapProcessor将图片处理成任何你想要的效果
.setDisplayer(new ZoomInBitmapDisplayer())	//设置图片显示器，在处理完图片之后会调用BitmapDisplayer来显示图片，你可以通过BitmapDisplayer自定义任何你想要的方式来显示图片
.setProcessLoadingDrawable(false)    //设置不使用BitmapProcessor处理加载中图片
.setProcessLoadFailDrawable(false)   //设置不使用BitmapProcessor处理加载失败图片
.setProcessEmptyUriDrawable(false);  //设置不使用BitmapProcessor处理URI为空图片
```

配置好后调用display()方法的时候传进去即可，例如：
```java
ImageLoader.getInstance(getBaseContext()).display("http://b.zol-img.com.cn/desk/bizhi/image/4/1366x768/1387347695254.jpg", imageView, displayOptions);
```

DisplayOptions默认的配置是：
>* 开启内存缓存和硬盘缓存
>* DecodeMaxSize为当前设备屏幕的尺寸
>* Displayer为DefaultBitmapDisplayer（无任何动画效果效果）
>* 最大重试次数为2

####4.利用Configuration().putOptions()来管理多个DisplayOptions
当你有多个DisplayOptions的时候你要怎么去管理并方便的使用呢？别担心我已经为你提供了一个绝对可行的解决方案。

首先你需要定义一个枚举类来作为Options的标签，如下：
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
然后定义多个DisplayOptions，且通过ImageLoader.getInstance(getBaseContext()).getConfiguration().putOptions(Enum<?> enum, Options options)方法将DisplayOptions和Enum绑定并放进Configuratin中
```java
ImageLoader.getInstance(getBaseContext()).getConfiguration()
    .putOptions(DisplayOptionsType.GRID_VIEW, new DisplayOptions(getBaseContext())
        .setLoadingDrawable(R.drawable.image_loading)
        .setLoadFailDrawable(R.drawable.image_load_fail)
        .setProcessor(new ReflectionBitmapProcessor()))
    .putOptions(DisplayOptionsType.VIEW_PAGER, new DisplayOptions(getBaseContext())
        .setLoadFailDrawable(R.drawable.image_load_fail)
        .setDisplayer(new ZoomOutBitmapDisplayer()))
    .putOptions(DisplayOptionsType.LIST_VIEW, new DisplayOptions(getBaseContext())
        .setLoadingDrawable(R.drawable.image_loading)
        .setLoadFailDrawable(R.drawable.image_load_fail)
        .setProcessor(new CircleBitmapProcessor()))
    .putOptions(DisplayOptionsType.GALLERY, new DisplayOptions(getBaseContext())
        .setLoadingDrawable(R.drawable.image_loading)
        .setLoadFailDrawable(R.drawable.image_load_fail)
        .setProcessor(new RoundedCornerBitmapProcessor()));
```
然后在使用的时候就可以调用ImageLoader.getInstance(context).display(String imageUri, ImageView imageView, Enum<?> optionsName)方法来传入对应的枚举来显示图片了，ImageLoader会根据你传入的枚举从Configuration中取出对应的DisplayOptions。
```java
ImageLoader.getInstance(context).display(imageUrls[position], viewHolder.image, OptionsType.GALLERY);
```
注意：如果无法从Configuration中获取DisplayOptions的话ImageLoader就会创建一个默认的DisplayOptions。