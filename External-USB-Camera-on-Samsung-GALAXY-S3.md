## 前言
从Android 3.1起，部分手机厂商就开始支持`USB OTG`的协议，该协议支持让USB设备，例如播放器或手机作为主机，允许USB随身碟、鼠标或键盘与其连接。而我们要实现的就是：在Android设备上使用USB摄像头。在实现过程中，能够使用的设备有[Google Nexus 7][0], [Samsung Galaxy S3][1] 等，在此要先感谢一下土豪导师的在设备上的大力支持，哈哈。在N7上的过程比较顺利，当外部USB设备插上之后就会自动创建出`/dev/video0`这个节点，然后按照[SimpleWebCam][2]中的说明编译安装上相应的APK后能够在应用程序中看到摄像头Preview的图像。其大致实现的原理：N7中Android 4.3内核的驱动支持该摄像头设备，能够采用V4L2的API对摄像头进行操作，而在APK中采用JNI的技术，实现了USB摄像头的预览功能。接下来将重点总结我在Samsung GALAXY S3实现的过程，因为该设备拿到手后插入USB摄像头并没有任何反应。

## 软硬件环境
1. 手机设备：Samsung Galaxy S3 GT-I9300
2. Android版本：4.1.2
3. 内核版本：3.0.31-1042642
4. Huawei/华为 mate MT1-U06 D2/C9800 P6 OTG线
5. USB摄像头：Logitech HD Webcam C270
6. 操作系统：Ubuntu 12.04 64bit

## 过程





[0]: http://www.google.com/nexus/7/
[1]: http://www.samsung.com/global/galaxys3/
[2]: https://bitbucket.org/neuralassembly/simplewebcam