Spear会帮你自动处理取消请求，因此你不必刻意关注怎么去取消一个请求，或者该在什么时候去取消一个请求

####Spear会在什么时候自动取消请求？
>* ImageView重用的时候会自动取消之前的请求
>* 当ImageView onDetachedFromWindow的时候也会自动取消请求

####如果我想主动强制取消怎么办？

方法1：

在执行fire()或SpearImageView.setImageFrom***()方法之后你会得到一个RequestFuture，你可以通过RequestFuture查看请求是否结束会或取消请求

方法2：

你可以通过Spear.cancel(ImageView)来取消请求

``取消请求的时候如果正在读取数据，那么就会立马停止读取并结束，因此可以保证及时处理新的请求``