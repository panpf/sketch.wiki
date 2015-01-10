Spear支持暂停和恢复功能，暂停之后Spear就只会从内存中去找图片，如果找不到就不会从本地或网络上去找，这样可以进一步提升列表的滑动流畅度，例如：

```java
listView.setOnScrollListener(new OnScrollListener(){
    @Override
    public void onScrollStateChanged(AbsListView view, int scrollState){
        if(scrollState == SCROLL_STATE_IDLE){
            // 可以加载新图片了
            Spear.with(context).resume();
            
            // 刷新列表加载新图片
            ((BaseAdapter)listView.getAdapter()).notifyDataSetChanged();
        }else{
            // 暂停加载新图片
            Spear.with(context).pause();
        }
    }
    
    @Override
    public void onScroll(AbsListView view, int firstVisibleItem, int visibleItemCount, int totalItemCount){
        
    }
});
```

注意：
>* 在配置较高的设备上不建议使用此功能，因为实时显示图片的体验要远高于滑动时暂停加载新图片的体验。特别是在列表页点击进入一个新页面又返回的时候，由于新页面加载了新的图片把列表页中图片的缓存挤掉了，回到列表后就会刷新一下重新加载图片，这个体验很不好。Spear已经对此做了非常多的优化，可以保证滑动列表时实时加载图片的流畅度，除非你的列表特别复杂，否则不会卡。
>* 那么此功能我是加着玩的嘛？当然不是，在一些比较老性能很差劲的设备上，开启此功能还是很有必要的。你可以通过Androdi版本号进行判断，通常版本比较老的设备性能就会比较差。