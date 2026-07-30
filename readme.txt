本文件夹包含图片处理工具的所有源代码与核心素材

文件描述：
1.Main_qml:
UI 与交互逻辑层。实现了响应式界面布局、手势缩放算法及裁切框边界约束逻辑。
2.image_h/image_cpp:
核心业务 C++ 类。实现高精度图像裁切、双重递归压限算法及 Android 16 JNI 相册同步。
3. CMakeLists.txt:
工程构建文件。人工配置了 Qt 6 模块依赖及 Android 平台特定链接。
4. main.cpp：
程序入口。完成 C++ 逻辑类与 QML 环境的属性绑定与初始化。
5. AndroidManifest.xml：
Android 系统配置文件。人工适配了 API 36 (Android 16) 的启动元数据。
6.测试图片：
本图片由ai生成
7.tool.ico
软件图标
【编译说明】
本源码在 Qt 6.11/ Android 16 环境下调试通过。
