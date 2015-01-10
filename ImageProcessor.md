ImageProcessor是用来在ImageDecoder解码完图片之后在对图片进行处理的，因此你可以利用ImageProcessor将图片处理成任何你想要的效果。

Spear内置了三种ImageProcessor：
>* CircleImageProcessor：圆形图片处理器，除了裁剪功能之外还会将图片处理成圆形的；
>* ReflectionImageProcessor：倒影图片处理器，除了裁剪功能之外还会将图片处理成倒影效果的。另外倒影的高度以及倒影的距离都可以通过构造函数来自定义；
>* RoundedCornerImageProcessor：圆角图片处理器，除了裁剪功能之外还会将图片处理成圆角的，另外圆角的半径可以通过构造函数来自定义。

`注意：`
>* 所有ImageProcessor都会使用resize作为新创建的Bitmap的尺寸，如果reszie为null，新不会改变尺寸；如果resize大于图片的尺寸，则会根据原图的尺寸适当的缩小resize，总之保证不会让新创建的图片比原图还大

###自定义ImageProcessor
自定义ImageProcessor有以下几点需要注意：

1. 通过ImageProcessor的process()方法传进去的Bitmap在你处理完之后你无需回收它，Spear会去处理；
2. 在处理的过程中如果你多次创建了新的Bitmap，那么你新创建的Bitmap在你用完之后一定要记得回收掉。
3. 如果resize不为null，你一定要用resize来作为新创建的Bitmap的尺寸，然后配合ScaleType将原图绘制到新图片上，最后再加上你的效果，具体resize的处理规则你可以参考内置的几种ImageProcessor，最重要的是要保证新创建的Bitmap不能比原图大
4. 如果ScaleType为null，那么你需要用ScaleType.FIT_CENTER来代替

自定义完后调用LoadOptions、DisplayOptions、LoadReuqest.Builder、DisplayRequest.Builder等类的processor(ImageProcessor processor)方法设置即可