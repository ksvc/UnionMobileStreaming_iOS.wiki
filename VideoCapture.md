## 视频采集
*  [UnionAVFCapture][1]基于iOS的AVFoundation接口实现的视频采集功能

## 1. 基本步骤

* 创建视频采集对象
```
NSString *capPreset = AVCaptureSessionPreset640x480;
AVCaptureDevicePosition cameraPosition = AVCaptureDevicePositionFront;
_vCapDev = [[UnionAVFCapture alloc] initWithSessionPreset:capPreset cameraPosition:cameraPosition];
```

* 启动视频采集
```
[_vCapDev startCameraCapture];
```

* 停止视频采集
```
[_vCapDev stopCameraCapture];
```

* 用户自定义视频采集后回调

```
_vCapDev.videoProcessingCallback = ^(CMSampleBufferRef sampleBuffer){

}
```

## 2. 切换前后摄像头
```
- (void)rotateCamera
```

## 3. 闪光灯

* 当前采集设备是否支持闪光灯
```
- (BOOL)isTorchSupported
```

* 开关闪光灯
```
- (void)toggleTorch
```

* 设置闪光灯状态
```
- (void)setTorchMode:(AVCaptureTorchMode)mode
```

**注意需要判断是否支持闪光灯，通常只有后置摄像头支持闪光灯**

## 4. 获取AVCaptureDevice

```
AVCaptureDevice *dev = _vCapDev.inputCamera;
```

本SDK中将一些常用的操作封装了API，比如切换前后摄像头，闪光灯等。而一些进阶的操作，则可以通过获取iOS系统的摄像头对象，然后调用系统API完成，更为详细的操作，请参考[APPLE文档][2]

[1]:https://ksvc.github.io/UnionMobileStreaming_iOS/doc/html/Classes/UnionAVFCapture.html
[2]:https://developer.apple.com/documentation/avfoundation/avcapturedevice