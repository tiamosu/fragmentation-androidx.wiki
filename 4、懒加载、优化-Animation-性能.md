### 懒加载

在使用 Fragment 过程中，有些场景需要懒加载，比如 FragmentAdapter 的懒加载、同级 Fragment 切换的懒加载，库中提供了
 `onLazyInitView(Bundle saveInstanceState)` 方法使用。

```kotlin
class LazyFragment : SupportFragment() {
    
    override fun onLazyInitView(savedInstanceState: Bundle?) {
        //懒加载
    }
}
```

### 优化 Animation 性能

在复杂 Fragment 页面，第一次 start 时，会导致该 Fragment 因复杂初始化和动画的同时进行，导致动画卡顿问题，库中提供一个解决方案：`onEnterAnimationEnd(Bundle saveInstanceState)` 的回调方法。

该方法会在转场动画结束后调用，如果没有动画则在 onActivityCreated 时调用，此时在 `onEnterAnimtionEnd(Bundle saveInstanceState)` 里初始化复杂数据，可以避免保证 Fragment 动画的流畅。

```kotlin
class LazyFragment : SupportFragment() {

    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View? {
        //这里仅给toolbar设置标题，返回箭头等轻量UI的操作
        return super.onCreateView(inflater, container, savedInstanceState)
    }

    override fun onEnterAnimationEnd(savedInstanceState: Bundle?) {
        //这里设置 Listener、各种 Adapter、请求数据等等
    }
}
```

> 此外，竖直动画在视觉上会比横向动画更流畅