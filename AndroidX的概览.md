Android 9.0(API level 28)发布时，AndroidX也作为一个新的支持库发布出来了。AndroidX时Jetpack的一部分，它包含了现有的支持库和最新的Jetpack组件。

AndroidX 与 Android 操作系统分开提供，并与各个 Android 版本向后兼容。AndroidX 完全取代了支持库(android.support.v7或android.support.v4)，不仅提供同等的功能，而且提供了新的库。所以对于使用AndroidX后，不需要因为使用v4还是v7库而烦恼了。

修改项目中的gradle.properties文件中将下面两个属性置为true就能完全使用AndroidX的库了。
android.useAndroidX：使用相应的 AndroidX 库，而非支持库 
android.enableJetifier：重写其二进制文件，自动迁移现有的第三方库以使用 AndroidX

资料：https://www.jianshu.com/p/433979098860

Android Jetpack组件的使用：
https://developer.android.google.cn/jetpack

