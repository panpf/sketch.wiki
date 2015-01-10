ImageDecoder是专门用来解码图片的，默认的实现是DefaultImageDecoder，你可以自定义inSampleSize计算规则或ImageDecoder

###DefaultImageDecoder
DefaultImageDecoder在遇见1x1的图片时会当做错误处理

###自定义inSampleSize计算规则
首先你需要继承DefaultImageSizeCalculator，并重写calculateInSampleSize(int, int, int, int)方法，
然后调用Spear.with(context).getConfiguration().setImageSizeCalculator(ImageSizeCalculator)方法设置
###自定义ImageDecoder
自定义ImageDecoder有以下几点需要注意：

1. 首先需要记录图片的原始尺寸以及inSampleSize并在解码成功之后调用DecodeListener.onDecodeSuccess(Bitmap, Point, int)传进去
2. 你需要判断一下maxsize是否为null并作出不同的处理
3. 你要做的就是流程和BitmapFactory.Options的处理，真正解码时你需要调用DecodeListener.onDecode(BitmapFactory.Options)来解码
4. 计算inSampleSize时要调用spear.getConfiguration().getImageSizeCalculator().calculateInSampleSize(int, int, int, int)计算

完成之后调用Spear.with(context).getConfiguration().setImageDecoder(ImageDecoder)设置即可