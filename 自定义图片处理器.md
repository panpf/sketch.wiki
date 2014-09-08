####9.BitmapProcessor（图片处理器）
BitmapProcessor是用来在BitmapDecoder解码完图片之后在对图片进行处理的，因此你可以利用BitmapProcessor将图片处理成任何你想要的效果。ImageLoader默认提供了四种BitmapProcessor供你使用：
>* TailorBitmapProcessor：图片裁剪处理器，可以将图片按照ProcessSize的尺寸进行裁剪
>* CircleBitmapProcessor：圆形图片处理器，可以将图片处理成圆形的，如示例图所示；
>* ReflectionBitmapProcessor：倒影图片处理器，可以将图片处理成倒影效果的，如示例图所示。另外倒影的高度以及倒影的距离都可以通过构造函数来自定义；
>* RoundedCornerBitmapProcessor：圆角图片处理器，可以将图片处理成圆角的，如示例图所示。另外圆角的半径可以通过构造函数来自定义

以上几种BitmapProcessor都会使用ProcessSize作为新创建的Bitmap的尺寸

如果你想自定义的话只需实现BitmapProcessor接口，然后调用Options.setBitmapProcessor(BitmapProcessor processor)应用即可，另外有几点需要注意：
>* BitmapProcessor接口有一个叫getTag()的方法，此方法的目的是获取一个能够标识当前BitmapProcessor的字符串用来组装图片的缓存ID。如果本地同一张图片使用不同的BitmapProcessor处理的话，最后的效果是不一样的，那么在内存中的缓存ID就不能一样，所以你要保证getTag()方法返回的字符串一定是独一无二的；
>* 通过BitmapProcessor的process()方法传进去的Bitmap在你处理完之后你无需释放它，ImageLoader会去处理的；
>* 在处理的过程中如果你多次创建了新的Bitmap，那么在你用完之后一定要记得释放。
>* 如果processSize不为null，那么你新创建的Bitmap的尺寸一定要跟processSize一致
