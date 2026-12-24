# 工作咩闹钟 做Window电脑显示器的上位机

可以将任意显示器画面同步到任意Linux设备上，比如 Buildroot的智能音箱，Kindle，KVM或路由器上的小屏幕  
无需任何依赖，直接写drm或fb  
只需要电脑5%的CPU和2%的GPU，远低于Sunshine和Spacedesk

## 如何使用
直接双击运行也行

```cmd
displayPost.exe <url> [fps=30] [monitor=1] [rotation=0] [quality=90] [color=0]
```

- `url`: 工作咩闹钟Web后台地址，比如 `http://192.168.1.154:8080`,而Android端，端口和Web后台不同，是`8880`，比如 `http://192.168.1.154:8880`
- `fps`: 每秒帧率，默认 `30`
- `monitor`: Windows的显示器编号，默认 `1`
- `rotation`: 屏幕旋转，0/90/180/270，默认不转
- `quality`: JPEG图像质量，范围 `0` 到 `100`，默认 `75`
- `color`: 色彩处理模式：0 自动（默认），1 彩色，2 灰度，3 Floyd-Steinberg 黑白抖动，4 Bayer 4x4 黑白抖动，5 二值化黑白，6 四合一（宽、高各缩小为fbinfo的一半）

比如:
```cmd
displayPost.exe http://192.168.2.195:8080/ 30 1 90 75
```

### 有线连接
可以使用adb的端口转发，左边是电脑上的端口，右边是设备上的端口，然后上位机连接电脑的端口
```
adb forward tcp:18880 tcp:8880
loopbackPost.exe 127.0.0.1:18880
```

