###用途
resize用来精确修改图片的尺寸，以最大限度的节省内存

###举例
我们知道使用maxsize可以加载合适尺寸的图片到内存中，那么有的时候我们可能还需要更加精确的尺寸，例如如下需求：

我们要做一个显示图片缩略图的GridView，每行3个。那么每个Item中ImageView的宽高就是屏幕宽度除以3，假设是300x300。而我们所要加载的图片的尺寸可能是1000x500的，经maxsize限制后加载到内存中的图片的尺寸为500x250。而我们只需要一张300x300的，显然如果把500x250的图片直接放到ImageView上显示会浪费一部分内存，那么我们就可以设置resize为300x300，让ImageProcessor根据500x250的原图创建一张300x300的图片

###使用resize
###缺省值
在使用load()方法加载图片的时候resize的缺省值是null
在使用display()方法加载图片的时候Spear会根据ImageView的固定宽高来计算resize，如下：
```java
public Builder(Spear spear, String uri, ImageView imageView) {
    this.spear = spear;
    this.uri = uri;
    this.imageView = imageView;

    if(imageView != null){
        ...

        // 根据ImageView的宽高计算resize
        this.resize = spear.getImageSizeCalculator().calculateImageResize(imageView);

        ...
    }
}
```
另外在调用options()方法批量设置属性的时候会比较options的resize和已有的resize，规则是谁小用谁，如下：
```java
public Builder options(DisplayOptions options){
    if(options == null){
        return null;
    }

    ...
    
    if(this.resize == null || (options.getResize() != null && spear.getImageSizeCalculator().compareResize(options.getResize(), this.resize) < 0)){
        this.resize = options.getResize();
    }
    ...

    return this;
}
```

####使用
在使用load()方法加载图片的时候由于默认值是null，所以需要你手动指定resize，例如：
```java
Spear.with(context).load(R.drawable.ic_launcher, new LoadListener(){...}).resize(300, 300).fire();
```

在使用display()方法显示图片的时候由于Spear会根据ImageView的固定宽高来计算resize，因此就不需要手动指定resize了，例如：
```java
Spear.with(context).display(R.drawable.ic_launcher).fire();
```
这样的好处就是如果你的ImageView的宽高单位是dp，那么在不同dpi的设备上宽高就会有所不同，而Spear就会根据不同的宽高计算出不同的resize，然后就能处理成合适尺寸的图片，这样既在低dpi设备上保证了较少的内存消耗，又在高dpi设备上保证了较好的显示效果

另外如果你想``强制修改resize``的话就需要在fire()之前调用resize()方法修改，例如：
```java
Spear.with(context).display(R.drawable.ic_launcher).resize(300, 300).fire();
```

###自定义resize计算规则

如果你对现有的resize计算规则不满意，那么你可以自定义resize计算规则

Spear提供了ImageSizeCalculator接口来支持自定义rexsize计算规则

首先你需要继承DefaultImageSizeCalculator类并重写calculateImageResize()方法

然后调用Spear.setImageSizeCalculator(ImageSizeCalculator)方法来设置使用你自定义的ImageSizeCalculator即可