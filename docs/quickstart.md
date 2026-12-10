# 快速接入

## 环境要求

| 项目 | 要求 |
|---|---|
| 芯片 | RK3566 / RK3568 / RK3576 / RK3572 |
| ABI | arm64-v8a |
| Android | 7.0（API 24）及以上，推荐 11 |
| 相机格式 | NV21 |
| 激活 | 首次联网激活，之后可完全离线 |

## 1. 加依赖

```groovy
android {
    defaultConfig {
        minSdkVersion 24
        ndk { abiFilters 'arm64-v8a' }
    }
}
repositories { flatDir { dirs 'libs' } }
dependencies {
    implementation(name: 'mego-face-core-2.0.0-rk356x', ext: 'aar') // 按芯片选包
}
```

AAR 按芯片分包（rk356x / rk3576 / rk3572 / 通用包），只放你需要的一份可减小安装包体积。

## 2. 激活

```java
LicenseManager lm = LicenseManager.getInstance(ctx);
if (!lm.isActivated()) {
    lm.activeOnLine("<激活码>", (ok, msg) -> Log.i("Face", ok + " " + msg));
}
```

## 3. 初始化（子线程）

```java
boolean ok = FaceEngine.getInstance().init(ctx);
FaceEngine.setMaxFaceNum(1);     // 同时识别人数
FaceEngine.setMinFaceSize(90);   // 只识别靠近设备的人（像素）
```

## 4. 注册

```java
int code = FaceEngine.getInstance().registerFaceWithCode(ctx, "/sdcard/zhangsan.jpg", "zhangsan");
// 0 成功；3 没检测到人脸；4 人脸太小；5 质量分低于门槛
```

## 5. 识别

```java
// 推荐先把 NV21 居中裁成正方形
List<FaceInfo> faces = FaceEngine.getInstance()
        .detectAndRecognize(ctx, squareNv21, size, size, 0, 0.48f);
for (FaceInfo f : faces) {
    if (!f.getFaceId().isEmpty() && f.getRecognizeScore() >= 0.48f) {
        // 识别成功
    }
}
```

## 6. Flutter

提供 Flutter 插件 `mego_face_sdk`（主类 `MegoFaceSdk`），试用包内附示例。

完整 API 手册、错误码、推荐参数随试用包提供。申请方式见 [README](../README.md#申请免费试用)。
