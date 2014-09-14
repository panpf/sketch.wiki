ImageDisplayer是最后用来显示图片的，Spear提供了以下四种ImageDisplayer：
>* DefaultImageDisplayer： 默认的图片显示器，没有任何动画效果；
>* ZoomInImageDisplayer：由小到大效果显示器，比例是0.5f到1.0f；
>* ZoomOutImageDisplayer：由大到小效果显示器，比例是1.5f到1.0f；
>* OriginalFadeInImageDisplayer： 原图过渡效果显示器，如果ImageView当前显示的有图片就用已有的图片和新的图片生成一个过渡图片（TransitionDrawable）；
>* ColorFadeInImageDisplayer：颜色过渡显示器，你可以指定一种颜色作为过渡效果的起始色。

默认的DefaultImageDisplayer

注意：请慎用OriginalFadeInImageDisplayer，因为当两张图片的比例不一致，但其中一张的比例非常接近ImageView时，TransitionDrawable会依照比较接近的那张图片作为标准强行将另一张图片拉伸

###自定义ImageDisplayer
自定义ImageDisplayer时有以下几点需要注意：

1. 要先过滤一下bitmapDrawable为null的情况
2. 调用startAnimation()执行动画之前要下调用clearAnimation()清理一下
3. 使用ImageDisplayer.DEFAULT_ANIMATION_DURATION作为动画持续时间