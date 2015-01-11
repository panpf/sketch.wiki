ImageDisplayer是最后用来显示图片的，你可以通过ImageDisplayer实现更有趣的显示方式。

目前Spear内置了以下五种ImageDisplayer：
>* DefaultImageDisplayer： 默认的图片显示器，没有任何动画效果；
>* ZoomInImageDisplayer：由小到大效果显示器，比例是0.5f到1.0f；
>* ZoomOutImageDisplayer：由大到小效果显示器，比例是1.5f到1.0f；
>* TransitionImageDisplayer： 原图过渡效果显示器，如果ImageView当前显示的有图片，就会用已有的图片和新的图片生成一个过渡图片（TransitionDrawable）；
>* ColorTransitionImageDisplayer：颜色过渡显示器，你可以指定一种颜色作为过渡效果的起始色。

`默认的是DefaultImageDisplayer`

`注意：`
    >* 在使用TransitionDrawable的时候，当两张图片的比例不一致，TransitionDrawable会依照尺寸比较大的图片强行将另一张图片拉伸，这样最终显示出来的效果就是变形的。
    >* 但是你在使用TransitionImageDisplayer的时候则无需担心此问题，因为当Spear发现你使用的是TransitionImageDisplayer，就会依照ImageView的layout size对loadingDrawable和最终的图片进行裁剪，以保证两者的比例都跟ImageView的layout size一样，这样就不会变形了

###自定义ImageDisplayer
自定义ImageDisplayer时有以下几点需要注意：

1. 要先过滤一下bitmapDrawable为null的情况
2. 调用startAnimation()执行动画之前要下调用clearAnimation()清理一下
3. 使用ImageDisplayer.DEFAULT_ANIMATION_DURATION作为动画持续时间