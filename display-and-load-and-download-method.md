Spear除了有display()方法用来显示图片之外，还有load()用来加载图片和download()方法用来下载图片

####download()、load()以及display()之间的关系

>* download()：下载图片，此方法仅仅实现将图片下载到本地；
>* load()：加载图片，此方法在将图片下载到本地之后会将图片加载到内存并实现本地缓存功能；
>* display()：显示图片，此方法在将图片下载并加载到内存之后，会将图片放到内存缓存中，然后显示在ImageView上，并实现内存缓存。

实际上整个显示图片的过程可分为下载、加载和显示三部分，这三个方法正好对应这三部分，因此你可以根据你的需求选择不同的方法来处理图片

在前面我们都知道了display()的用法，而load()和download()的用法则同display()一模一样，唯一的区别是能设置的参数会比display()

下面是属性表

<table>
    <tr>
        <th>属性</th> <th>download</th> <th>load</th> <th>display</th> <th>默认值</th>
    </tr>
    <tr>
        <th>diskCache</th> <th>true</th> <th>true</th> <th>true</th> <th>true</th>
    </tr>
    <tr>
        <th>diskCachePeriodOfValidity</th> <th>true</th> <th>true</th> <th>true</th> <th>0（永久有效）</th>
    </tr>
    <tr>
        <th>maxsize</th> <th>false</th> <th>true</th> <th>true</th> <th>设备屏幕尺寸的1.5倍</th>
    </tr>
    <tr>
        <th>resize</th> <th>false</th> <th>true</th> <th>true</th> <th>null</th>
    </tr>
    <tr>
        <th>ImageProcessor</th> <th>false</th> <th>true</th> <th>true</th> <th>null</th>
    </tr>
    <tr>
        <th>ScaleType</th> <th>false</th> <th>true</th> <th>true</th> <th>ScaleType.FIT_CENTER</th>
    </tr>
    <tr>
        <th>memoryCache</th><th>false</th><th>false</th><th>true</th><th>true</th>
    </tr>
    <tr>
        <th>ImageDisplayer</th><th>false</th><th>false</th><th>true</th><th>DefaultImageDisplayer（无任何特效）</th>
    </tr>
    <tr>
        <th>loadingDrawable</th><th>false</th><th>false</th><th>true</th><th>null</th>
    </tr>
    <tr>
        <th>loadFailedDrawable</th><th>false</th><th>false</th><th>true</th><th>null</th>
    </tr>
    <tr>
        <th>listener</th><th>true</th><th>true</th><th>true</th><th>null</th>
    </tr>
    <tr>
        <th>progressCallback</th><th>true</th><th>true</th><th>true</th><th>null</th>
    </tr>
</table>