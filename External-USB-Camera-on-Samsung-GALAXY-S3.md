### 前言
从Android 3.1起，部分手机厂商就开始支持`USB OTG`的协议，该协议支持让USB设备，例如播放器或手机作为主机，允许USB随身碟、鼠标或键盘与其连接。而我们要实现的就是：在Android设备上使用USB摄像头。在实现过程中，能够使用的设备有[Google Nexus 7][0], [Samsung Galaxy S3][1] 等，在此要先感谢一下土豪导师的在设备上的大力支持，哈哈。在N7上的过程比较顺利，当外部USB设备插上之后就会自动创建出`/dev/video0`这个节点，然后按照[SimpleWebCam][2]中的说明编译安装上相应的APK后能够在应用程序中看到摄像头Preview的图像。其大致实现的原理：N7中Android 4.3内核的驱动支持该摄像头设备，能够采用V4L2的API对摄像头进行操作，而在APK中采用JNI的技术，实现了USB摄像头的预览功能。接下来将重点总结我在Samsung GALAXY S3实现的过程，因为该设备拿到手后插入USB摄像头并没有任何反应。

### 软硬件环境
1. 手机设备：Samsung Galaxy S3 GT-I9300
2. Android版本：4.1.2
3. 内核版本：3.0.31-1042642
4. Huawei/华为 mate MT1-U06 D2/C9800 P6 OTG线
5. USB摄像头：Logitech HD Webcam C270
6. 操作系统：Ubuntu 12.04 64bit

### 过程
__问题分析__

目前在网络上能够找到的相关实现说明比较靠谱的就是日本某公司的[R&D Summary][3]博客，值得一提的是他提供的USB Camera Trail这个应用，纯软件实现，不需要自定义内核及驱动，在我的米2，N7等设备上测试均可顺畅使用，大致原理应该是利用了`USB Host`的API是实现，但是由于我对这种实现方式了解比较少，自己实现起来难度较大，而目前这个项目又是一个短期项目，没有足够的时间做实现工作。因此，我决定采取另外一条途径：Customizing Android Framework/Kernel，在Stack Overflow上也能够找到相应的[经验指导][4]。

值得思考的问题，为什么在N7的4.3设备上节点能够顺利的创建出来，而S3却不行？昨天我一开始的想法是试试重新刷系统，就在我想这样做的时候，我突然觉得应该去看看目前N7中支持该外部摄像头的模块是哪一个？在Google的过程中，我看到了这样的一个问答：How can I get a list of all the active kernel drivers on my Android system? [Link][5]，在第二个回答中我找到了在他的设备上执行`ls /sys/module`的输出，扫过一眼之后我留意到了`uvcvideo`。

`UVC`，USB Video Class的简写。在linux中，支持该协议的设备能够通过相应的软件即可使用，更详细的信息请阅读：[Linux UVC driver and tools][6]。这个驱动编译后的模块就是上面提到的uvcvideo。

因此，我决定尝试单独编译该模块做测试。

__编译过程__

* 交叉编译环境：我采用的编译器版本是`arm-eabi-4.4.3`，一开始用官网4.6报了不少错误。
* 三星提供的GT-I9300内核源代码：在http://opensource.samsung.com/ 上搜索`GT-I9300`即可，我用的是最新的：GT-I9300_JB_Opensource_Update9.zip
* 解压开文件可以得到两个文件，分别是`Kernel.tar.gz`，`Platform.tar.gz`，创建目录，解压内核源码
```bash
$ unzip GT-I9300_JB_Opensource_Update9.zip
$ mkdir kernel && mv Kernel.tar.gz kernel && cd kernel
$ tar -zxvf Kernel.tar.gz
```

* 配置编译器路径和生成.config文件
```bash
#用vim编辑器打开，找到变量CROSS_COMPILE并设置好交叉编译工具的路径。
#例如在我的配置中为：
# CROSS_COMPILE	?= /home/zcb/Github/android_prebuilt_toolchains/arm-eabi-4.4.3/bin/arm-eabi-
$ gvim Makefile
$ make arch=arm m0_00_defconfig
```

* 添加我们所需要的模块并编译
```bash
# 将选项CONFIG_USB_VIDEO_CLASS设置为模块，即：CONFIG_USB_VIDEO_CLASS=m
$ gvim .config
$ make -j4
```

* 将生成的`uvcvideo.ko`，（位于kernel/drivers/media/video/uvc目录下）发送到手机中，并使用`insmod`加载该驱动模块
```bash
$ adb push uvcvideo.ko /sdcard
$ adb shell
$ su
$ insmod /sdcard/uvcvideo.ko
```

* 插入摄像头，检查/dev/下video*节点的修改时间，如果出现了一个节点的修改时间是刚刚插入的时间，那么，恭喜你！剩下来的事情就非常简单了。
```bash
$ ls -l /dev/video*

# 假设更新的节点就是/dev/video0，采用下面命令修改权限以允许SimpleWebCam读取
$ chmod 777 /dev/video0    
```

[0]: http://www.google.com/nexus/7/
[1]: http://www.samsung.com/global/galaxys3/
[2]: https://bitbucket.org/neuralassembly/simplewebcam
[3]: http://www.infinitegra.co.jp/en/solution/AndroidUsbCam.htm
[4]: http://stackoverflow.com/questions/8963897/use-usb-camera-on-android-application
[5]: http://stackoverflow.com/questions/8901631/how-can-i-get-a-list-of-all-the-active-kernel-drivers-on-my-android-system
[6]: http://www.ideasonboard.org/uvc/