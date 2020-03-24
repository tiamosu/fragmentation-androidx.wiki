fragmentation-androidx 库提供一个类似 Android 事件分发机制的 Back 键监听机制：

按下 Back 键，事件首先传递到 Activity 内栈顶的 Fragment，如果该 Fragment 有子 Fragment，则传递到子栈内的栈顶子 
 Fragment，依次类推；

如果栈顶子 Fragment 不处理该事件，则向上传递（栈底还有子 Fragment 则向栈底传递，如果没有则向父 Fragment 传递，最终到
 SupportActivity）

如果处理该事件，则消费该事件，不再向上传递。

* 对于 SupportActivity

注意：请不要复写 onBackPressed() 方法，改为复写 onBackPressedSupport()

```kotlin
// 任意 Fragment 的 onBackPressedSupport() 返回 true，该方法都不会被回调
override fun onBackPressedSupport(): Boolean {
    return super.onBackPressedSupport()
}
```

* 对于 SupportFragment

如果return true，则消费该事件，不再向上传递。

```kotlin
override fun onBackPressedSupport(): Boolean {
    return super.onBackPressedSupport()
}
```