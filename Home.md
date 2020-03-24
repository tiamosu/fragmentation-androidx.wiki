# fragmentation-androidx

### fragmentation-androidx 框架可以实现单 Activity + 多 Fragment

* 使用简单，启动 Fragment 方式，类似 Activity
* 支持动画
* 支持自定义事务
* 支持启动模式
* 可以通过 extends、implements 方式来使用

# 项目结构

* fragmentation-androidx 为了方便大家使用，实现了Activity 和 Fragment，可以 extends SupportActivity 和
 SupportFragment
* fragmentation-core-androidx 核心库，启动、事务、动画、启动模式等等一切核心实现，都是在这里
* fragmentation-swipeback-androidx 支持界面滑动退出