ImageDownloader是用来下载图片的，默认的实现是HttpUrlConnectionImageDownloader

###设置超时时间和重试次数
```java
// 设置连接超时时间为20秒
Spear.with(context).getConfiguration().getImageDonwloader().setConnectTimeout(20 * 1000);

// 设置最大重试次数为2
Spear.with(context).getConfiguration().getImageDonwloader().setMaxRetryCount(2);
```

注意：
>* 关于最大重试次数需要注意一下，默认的最大重试次数为1，意思是当首次下载失败之后只需重试一次即可。
>* 连接超时时间默认为10秒

###自定义ImageDownloader
自定义ImageDownloader有以下几点需要注意：

1. 实现根据URI加锁机制，防止重复下载，并且在download()方法中要先上锁，并且在结束的时候解锁，例如：
    ```java
    @Override
    public Object download(DownloadRequest request) {
        // 根据下载地址加锁，防止重复下载
        ReentrantLock urlLock = getUrlLock(request.getUri());
        urlLock.lock();
    
        // 下载处理
        ...
    
        // 释放锁
        urlLock.unlock();
        return result;
    }
    ```
2. 在取到锁之后立马过滤已取消的请求，并且检查缓存文件是否已存在，如果已存在就返回缓存文件，例如：
    ```java
    // 如果已经取消了就直接结束
    if (request.isCanceled()) {
        return null;
    }

    // 如果缓存文件已经存在了就直接返回缓存文件
    File cacheFile = request.getCacheFile();
    if (cacheFile != null && cacheFile.exists()) {
        return cacheFile;
    }
    ```
3. 在每个关键步骤及时检查请求是否已取消
4. 根据缓存文件是否为null，决定将数据保存到缓存文件还是内存中，并在最终返回结果的时候返回缓存文件或是字节数组
5. 实现isDownloadingByCacheFilePath(String)方法，此方法将判断指定的缓存文件是否正在下载，因此你需要用一个Set来保存每个文件的下载状态，以保证下载过程中调用isDownloadingByCacheFilePath(String)会返回true，当然也要在下载结束后让其返回false。这样做的目的是因为在决定一个需要缓存的请求是要从本地读取缓存文件还是从网络下载的方法就是判断缓存文件是否已存在，但是如果一个文件正在下载，这时候这个缓存文件存在，但是它还没有下载完毕还不完整，所以不能用
6. 实现重试机制，并根据maxRetryCount决定重试次数
7. 在创建缓存文件之前要先调用request.getSpear().getConfiguration().getDiskCache().applyForSpace(long)申请空间，当返回true的时候说明申请成功，才能继续
8. 在读取数据的时候要回调progressCallback，同时还要严格遵守progressCallbackNumber所限制的回调次数

详情请参考HttpClientImageDownloader

自定义完成之后调用Spear.with(context).getConfiguration().setImageDownloader(ImageDownloader)设置即可