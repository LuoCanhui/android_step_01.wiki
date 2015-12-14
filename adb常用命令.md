* adb devices    列出所有的设备
* adb start-server    开启adb服务
* adb kill-server    关闭adb服务
* adb logcat    查看log
* adb install  安装apk
* adb -s <模拟器名称> install <应用程序（加扩展名）>   安装应用到指定模拟器
* adb uninstall + 应用的包名  卸载apk
* adb pull <remote> <local> 取文件
* adb push <local> <remote> 存文件
* adb shell  进入到手机命令行终端
* adb shell   —>  monkey命令  冒烟测试...
  * adb shell monkey -p <程序的包名> -v <事件的数量>
* emulator -avd <模拟器名称>  开启指定模拟器
