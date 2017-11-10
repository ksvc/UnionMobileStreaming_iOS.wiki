## 一. SDK集成方法介绍   
### 1.1 系统要求    
* 最低支持iOS版本：iOS 8.0
* 最低支持iPhone型号：iPhone 5
* 支持CPU架构： armv7,armv7s,arm64(和i386,x86_64模拟器)
* 含有i386和x86_64模拟器版本的库文件，推流功能无法在模拟器上工作

### 1.2 下载工程
本SDK 提供如下列出获取方式:     

#### 1.2.1 从[github](git@github.com:ksvc/UnionMobileStreaming_iOS.git) clone

目录结构如下所示:  
- demo        : demo工程为UnionMobileStreaming ，演示本SDK的主要接口的使用
- doc/docset  : appleDoc风格的接口文档，安装后可在xcode中直接看到方法和属性的文档
- doc/html    : appleDoc风格的网页版接口文档，也可查看[在线版](https://ksvc.github.io/UnionMobileStreaming_iOS/doc/html/index.html)
- prebuilt    : 预编译库的头文件和库文件
- source      : 顶层kit类的源代码
- example     : 第三方编码/发送功能集成实例

```
$ git clone git@github.com:ksvc/UnionMobileStreaming_iOS.git UnionMobileStreaming_iOS --depth 1
```

### 1.3 开始运行demo工程

demo 目录中已经有一个Podfile, 指定了本地开发版的pod    
在demo目录下执行如下命令, 即可开始编译运行demo  
```
$ cd demo
$ pod install
$ open UnionStreamDemo.xcworkspace
```

注意:
1. 更新pod之后, 需要打开 xcwrokspace, 而不是xcodeproj