### onSupportVisible()， onSupportInvisible()

`onSupportVisible()` 等生命周期调用顺序：`onActivityCreated()` -> `onResume()` -> `onSupportVisible` -> `onLazyInitView()` -> `onSupportInvisible()` -> `onPause()`

```kotlin
class MyFragment : SupportFragment() {

    override fun onSupportVisible() {
        //当该 Fragment 对用户可见时
    }

    override fun onSupportInvisible() {
        //当该 Fragment 对用户不可见时
    }
}
```

这2个方法会在 Fragment 可见时回调，即：只要该 Fragment 对用户可见时，即会被调用，包括嵌套的子 Fragment。

比如 A 内有个子 FragmentB，B 通过 A startFragment(C) （此时 A 和 C 是同级 Fragment），当你 pop(C) 时，A 和 B 的
 onSupportVisible() 都会被回调。

我相信这2个方法在单 Activity 多 Fragment 等嵌套较多的结构上，开发过程会方便很多！