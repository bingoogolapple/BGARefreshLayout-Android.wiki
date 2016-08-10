# 继承[BGARefreshViewHolder](https://github.com/bingoogolapple/BGARefreshLayout-Android/blob/master/library/src/main/java/cn/bingoogolapple/refreshlayout/BGARefreshViewHolder.java)，实现自定义下拉刷新和上拉加载更多效果

参考[BGAStickinessRefreshViewHolder](https://github.com/bingoogolapple/BGARefreshLayout-Android/blob/master/library/src/main/java/cn/bingoogolapple/refreshlayout/BGAStickinessRefreshViewHolder.java)、[BGAMoocStyleRefreshViewHolder](https://github.com/bingoogolapple/BGARefreshLayout-Android/blob/master/library/src/main/java/cn/bingoogolapple/refreshlayout/BGAMoocStyleRefreshViewHolder.java)、[BGANormalRefreshViewHolder](https://github.com/bingoogolapple/BGARefreshLayout-Android/blob/master/library/src/main/java/cn/bingoogolapple/refreshlayout/BGANormalRefreshViewHolder.java)的实现方式

**Tip:通过实现下面这个抽象方法实现自定义动画**
```java
/**
* 下拉刷新控件可见时，处理上下拉进度
*
* @param scale         下拉过程0 ==> 1，回弹过程1 ==> 0，没有加上弹簧距离移动时的比例
* @param moveYDistance 整个下拉刷新控件paddingTop变化的值，如果有弹簧距离，会大于整个下拉刷新控件的高度
*/
public abstract void handleScale(float scale, int moveYDistance)
```



