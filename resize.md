###用途
resize用来裁剪图片，以最大限度的节省内存

###举例
我们知道使用maxsize可以加载合适尺寸的图片到内存中，那么有的时候我们可能还需要更加精确的尺寸，例如如下需求：

我们要做一个显示图片缩略图的GridView，每行3个。那么每个Item中ImageView的宽高就是屏幕宽度除以3，假设是300x300。而我们所要加载的图片的尺寸可能是1000x500的，经maxsize限制后加载到内存中的图片的尺寸为500x250。而我们只需要一张300x300的，显然如果把500x250的图片直接放到ImageView上显示会浪费一部分内存，那么我们就可以设置resize为300x300，Spear最终就会一张250x250的图片

####使用
在使用load()方法加载图片的时候由于默认值是null，所以需要你指定resize，例如：
```java
Spear.with(context).load(R.drawable.ic_launcher, new LoadListener(){...}).resize(300, 300).fire();
```

在使用display()方法显示图片的时候也需要你指定resize，例如：
```java
Spear.with(context).display(R.drawable.ic_launcher).resize(300, 300).fire();
```
你也可以使用resizeByImageViewLayoutSize()方法让Spear用ImageView的layout size来作为resize，例如：
```java
Spear.with(context).display(R.drawable.ic_launcher).resizeByImageViewLayoutSize().fire();
```

注意：
>* 当原图尺寸的宽或高小于resize时，就会重新计算resize。原则就是保证新的resize小于等于原图尺寸并且比例同旧的resiz一样。例如原图宽高是500x250，resize是300x300，很现实250<300，那么调整后的resize就是250x250
>* 当你使用TransitionImageDisplayer作为displayer的时候会默认开启resizeByImageViewLayoutSize功能，因为不开启resizeByImageViewLayoutSize的话图片最终就会显示变形

###自定义resize计算规则

如果你对现有的resize计算规则不满意，那么你可以自定义resize计算规则

Spear提供了ImageSizeCalculator接口来支持自定义resize计算规则

首先你需要继承DefaultImageSizeCalculator类并重写calculateImageResize()方法

最后调用Spear.with(context).getConfiguration().setImageSizeCalculator(ImageSizeCalculator)方法来设置即可