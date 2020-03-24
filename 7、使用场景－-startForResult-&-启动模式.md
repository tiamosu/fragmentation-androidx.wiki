fragmentation-androidx 提供了类似 Activity 的启动方法:

* 启动新的 Fragment，并能接收到新 Fragment 的数据返回：`startForResult(toFragment: ISupportFragment?, requestCode: Int)`


下面是 DetailFragment `startForResult` ModifyTitleFragment 的代码：

```kotlin
class DetailFragment : SupportFragment() {

    //启动
    fun startForResult() {
        startForResult(ModifyDetailFragment.newInstance(mTitle), REQ_MODIFY_FRAGMENT)
    }

    override fun onFragmentResult(requestCode: Int, resultCode: Int, data: Bundle?) {
        super.onFragmentResult(requestCode, resultCode, data)
        if (requestCode == REQ_MODIFY_FRAGMENT && resultCode == ISupportFragment.RESULT_OK) {
            //在此通过 data 获取返回的数据
        }
    }
}

class ModifyDetailFragment : SupportFragment() {
    // 设置传给上个Fragment的数据
    private fun setResult() {
        val bundle = Bundle()
        bundle.putString("title", "xxxx")
        setFragmentResult(ISupportFragment.RESULT_OK, bundle)
    }
}
```

* 以某种启动模式启动 Fragment：`start(toFragment: ISupportFragment?, @ISupportFragment.LaunchMode launchMode: Int)`

下面是以 SingleTask 模式重新启动一个已存在的 Fragment 的标准代码： 比如：HomeFragment -> B Fragment -> C Fragment，C Fragment 以 SingleTask 模式重新启动 HomeFragment

```kotlin
private fun start() {
    // 任意同栈内的Fragment中：
    val fragment = findFragment(HomeFragment::class.java)
    val newBundle = Bundle()
    fragment?.putNewBundle(newBundle)

    // 在栈内的HomeFragment以SingleTask模式启动（即在其之上的Fragment会出栈）
    start(fragment, SINGLETASK)
}

class HomeFragment : SupportFragment() {

    override fun onNewBundle(args: Bundle) {
        // 在此可以接收到 SINGLETASK/SINGTOP 启动模式传递的数据  类似 Activity 中的 onNewIntent()
    }
}
```

