####10.BitmapDisplayer（图片显示器）
BitmapDisplayer是最后用来显示图片的，你可以通过BitmapDisplayer来以不同的动画来显示图片，默认提供以下三种（默认采用的是DefaultBitmapDisplayer）：
>* DefaultBitmapDisplayer： 默认的图片显示器，没有任何动画效果。
>* ZoomInBitmapDisplayer：由小到大效果显示器，比例是0.5f到1.0f。
>* ZoomOutBitmapDisplayer：由大到小效果显示器，比例是1.5f到1.0f。
>* OriginalFadeInBitmapDisplayer： 原图过渡效果显示器，如果ImageView当前显示的有图片就用已有的图片和新的图片生成一个过渡图片（TransitionDrawable）。
>* ColorFadeInBitmapDisplayer：颜色过渡显示器，你可以指定一种颜色作为过渡效果的起始色。

注意：请慎用过渡效果显示器，因为当两张图片的尺寸不一致，但其中一张的尺寸非常接近ImageView时，TransitionDrawable会依这张图片作为标准强行将另一张图片拉伸
