## 前言：核心概括

* loadRootX()系列方法，操作的对象是 孩子Fragment，为避免被强杀重启后重复load，建议在findChildFragment(ChildFragment.class)==null情况下才load

* startX()，popX()，find/getX()系列方法，操作的对象是 兄弟Fragment

* popChildX()，find/getChildX()系列方法，操作的对象是 孩子Fragment

> 通过上面3个概念配合详细的 API 以及栈视图，就可以轻松开发出单 Activity ＋ 多 Fragment 结构的 App。

### Application 初始化 API

```kotlin
    class App : Application() {

    override fun onCreate() {
        super.onCreate()

        Fragmentation.builder()
                // 设置 栈视图 模式为 （默认）悬浮球模式   SHAKE: 摇一摇唤出  NONE：隐藏， 仅在Debug环境生效
                .stackViewMode(Fragmentation.BUBBLE)
                .debug(true) // 实际场景建议.debug(BuildConfig.DEBUG)
                /*
                 * 可以获取到{@link me.yokeyword.fragmentation.exception.AfterSaveStateTransactionWarning}
                 * 在遇到After onSaveInstanceState时，不会抛出异常，会回调到下面的ExceptionHandler
                 */
                .handleException(object : ExceptionHandler {
                    override fun onException(e: Exception) {
                        // 以Bugtags为例子: 把捕获到的 Exception 传到 Bugtags 后台。
                        // Bugtags.sendException(e);
                    }
                })
                .install()
    }
}
```

### SupportActivity 独有 API

```kotlin
// 当 Fragment 根布局没有设定 background 属性时,
// fragmentation-androidx 默认使用 Theme 的 android:windowbackground 作为 Fragment 的背景,
// 可以通过该方法改变 Fragment 背景。
fun setDefaultFragmentBackground(@DrawableRes backgroundRes: Int)
```

### SupportHelper - API

```kotlin
// 查看栈视图 Dialog
SupportHelper.showFragmentStackHierarchyView(support: ISupportActivity)
// 打印查看栈视图 Log
SupportHelper.logFragmentStackHierarchy(support: ISupportActivity, TAG: String)
// 根据 class/tag 寻找 Fragment
SupportHelper.findFragment(fragmentManager: FragmentManager, fragmentTag: String)
```

## API 一览(除了特别标注的 API，对于其他 API，SupportActivity 和 SupportFragment 都具有)

#### 1、装载根Fragment，一般在findChildFragment(ChildFragment.class) == null 时 load

```kotlin
// 装载根 Fragment, 即 Activity 内的第一个 Fragment 或 Fragment 内的第一个子 Fragment
loadRootFragment(containerId: Int, toFragment: ISupportFragment?)
loadRootFragment(containerId: Int, toFragment: ISupportFragment?, addToBackStack: Boolean, allowAnimation: Boolean)

// 装载多个根Fragment，用于同级Fragment的场景，详情见新Demo的MainActivity
loadMultipleRootFragment(containerId: Int, showPosition: Int, toFragments: Array<out ISupportFragment?>)
```

附：同级 Fragment 场景下的切换

```kotlin
// show 一个 Fragment，hide 一个 Fragment； 主要用于类似微信主页那种 切换 tab 的情况
showHideFragment(showFragment: ISupportFragment?, hideFragment: ISupportFragment?)
```

#### 2、启动 Fragment

> 如果在 Activity 使用，则本质是 activity.getSupportFragmentManager().getTopFragment().start(f)

```kotlin
// 启动新的Fragment，启动者和被启动者是在同一个栈的
start(toFragment: ISupportFragment?)

// 以某种启动模式，启动新的Fragment
start(toFragment: ISupportFragment?, @ISupportFragment.LaunchMode launchMode: Int)

// 启动新的Fragment，并能接收到新Fragment的数据返回
startForResult(toFragment: ISupportFragment?, requestCode: Int)

// 启动目标Fragment，并关闭当前Fragment
startWithPop(toFragment: ISupportFragment?)

// 启动目标Fragment，并关闭targetFragment之上的Fragments
startWithPopTo(toFragment: ISupportFragment?, targetFragmentClass: Class<*>?, includeTargetFragment: Boolean)

// 可以使用 extraTransaction() + start() 来实现上面的各种 startXX() 设置更多功能
supportFragment.extraTransaction()
                .setTag(tag)  // 自定义tag
                .addSharedElement(xx).setLaunchMode(SINGLETASK).withPop(true).forResult(1)
                .start()
                .popTo(tag, includeTagFragment)
              //.dontAddToBackStack()
              //.add()
              //.remove(f) ...
```

下面的方法是SupportFragment才有的：

```kotlin
// replace 方式启动目标 Fragment，配合 replaceLoadRootFragment() 使用
replaceFragment(toFragment: ISupportFragment?, addToBackStack: Boolean)

// fragmentation-androidx 的事务内部是通过一个 ActionQueue 队列排队执行的，使用该方法可以将自定义任务（事务）入队执行
post(runnable: Runnable)
```

#### 3、出栈

```kotlin
// 出栈当前 Fragment (在当前 Fragment 所在栈内 pop)
pop()

// 出栈 targetFragment 之上的所有 Fragments
popTo(targetFragmentClass: Class<*>?, includeTargetFragment: Boolean)

// 如果想出栈后，紧接着 .beginTransaction() 开始一个新事务，请使用下面的方法：
// 该方法可以自定义出栈动画，可以让动画看起来更自然，如果对动画无要求，也可以使用 popTo() + 事务来执行
popTo(targetFragmentClass: Class<*>?, includeTargetFragment: Boolean, afterPopTransactionRunnable: Runnable?, popAnim: Int)
```

下面的方法是 SupportFragment 才有的，操作目标是子 Fragment：

```kotlin
popChild()
popToChild(targetFragmentClass: Class<*>?, includeTargetFragment: Boolean)
popToChild(targetFragmentClass: Class<*>?, includeTargetFragment: Boolean, afterPopTransactionRunnable: Runnable?)
popToChild(targetFragmentClass: Class<*>?, includeTargetFragment: Boolean, afterPopTransactionRunnable: Runnable?, popAnim: Int)
```

#### 4、查找 Fragment

```kotlin
// 获取所在栈内的栈顶 Fragment
getTopFragment();

// 获取当前 Fragment 所在栈内的前一个 Fragment
getPreFragment();

// 通过 class 获取所在栈内的某个 Fragment
findFragment(fragmentClass: Class<T>?)

下面的方法是 SupportFragment 才有的，从子栈内查找：

getTopChildFragment()
findChildFragment(fragmentClass: Class<T>?)
```

#### 5、输入法相关

因为 Fragment 被出栈时，不会自动隐藏软键盘，以及弹出软键盘有些麻烦，故提供下面2个方法

```kotlin
// 隐藏软键盘 一般用在hide时
hideSoftInput();

// 显示软键盘，调用该方法后，会在onPause时自动隐藏软键盘
showSoftInput(view: View)
```
