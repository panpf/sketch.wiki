RequestExecutor是用来执行请求的，默认的实现是DefaultRequestExecutor

###DefaultRequestExecutor简介
DefaultRequestExecutor包含三个线程池
>* 网络任务线程池：主要用来执行比较耗时的下载任务，核心线程数``5``个，最大线程数``10``；
>* 本地任务线程池：用来执行本地任务，例如assets、drawable、缓存图片等。核心线程数``1``个，最大线程数也是``1``个，这样一来本地任务可以一个一个加载；
>* 任务调度线程池：用来分发请求，其核心作用在于判断请求该放到网络任务线程池执行还是该放到本地任务线程池执行。核心线程数``1``个，最大线程数也是``1``个。

三种线程池的任务队列都是长度为20的有界队列，这样可以保证能够及时加载最新的任务。

###配置DefaultRequestExecutor
你可以通过DefaultRequestExecutor.Builder来创建DefaultRequestExecutor并通过其其它方法配置DefaultRequestExecutor。

###自定义RequestExecutor
不建议深度自定义RequestExecutor，因为这里面关于任务调度分发这块有点复杂，稍有不慎可能就会出问题。