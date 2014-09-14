ImageProcessor是用来在ImageDecoder解码完图片之后在对图片进行处理的，因此你可以利用ImageProcessor将图片处理成任何你想要的效果。Spear默认提供了四种ImageProcessor供你使用：
>* CutImageProcessor：图片裁剪处理器，可以将图片按照resize指定的尺寸进行裁剪；
>* CircleImageProcessor：圆形图片处理器，除了裁剪功能之外还会将图片处理成圆形的；
>* ReflectionImageProcessor：倒影图片处理器，除了裁剪功能之外还会将图片处理成倒影效果的。另外倒影的高度以及倒影的距离都可以通过构造函数来自定义；
>* RoundedCornerImageProcessor：圆角图片处理器，除了裁剪功能之外还会将图片处理成圆角的，另外圆角的半径可以通过构造函数来自定义。

所有ImageProcessor都会使用resize作为新创建的Bitmap的尺寸，如果reszie为null，新不会改变尺寸

###自定义ImageProcessor
自定义ImageProcessor有以下几点需要注意：

1. 通过ImageProcessor的process()方法传进去的Bitmap在你处理完之后你无需释放它，Spear会去处理；
2. 在处理的过程中如果你多次创建了新的Bitmap，那么在你新创建的在你用完之后一定要记得释放。
3. 如果resize不为null，你一定要用resize来作为新创建的Bitmap的尺寸，然后配合ScaleType将原图绘制到新图片上，最后再加上你的效果
4. 如果ScaleType为null，那么你需要用ScaleType.FIT_CENTER来代替

自定义完后调用LoadOptions、DisplayOptions、LoadReuqest.Builder、DisplayRequest.Builder等类的processor(ImageProcessor processor)方法设置