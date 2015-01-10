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