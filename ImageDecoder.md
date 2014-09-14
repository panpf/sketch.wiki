ImageDecoder是专门用来解码Bitmap的，默认的实现是DefaultBitmapDecoder，你可以自定义inSampleSize计算规则或BitmapDecoder

###自定义inSampleSize计算规则
首先你需要继承DefaultImageSizeCalculator，并重写calculateInSampleSize(int, int, int, int)方法，
然后调用Spear.with(context).setImageSizeCalculator(ImageSizeCalculator)方法设置
###自定义ImageDecoder
自定义ImageDecoder有以下几点需要注意：

1. 首先需要记录图片的原始尺寸以及inSampleSize并在解码成功之后调用DecodeListener.onDecodeSuccess(Bitmap, Point, int)传进去
2. 你需要判断一下maxsize是否为null并作出不同的处理
3. 在BitmapDecoder你要做的就是流程和BitmapFactory.Options的处理，真正解码时你需要调用DecodeListener.onDecode(BitmapFactory.Options)来解码
4. 计算inSampleSize时要调用spear.getImageSizeCalculator().calculateInSampleSize(int, int, int, int)计算

完成之后调用Spear.with(context).setImageDecoder(ImageDecoder)设置