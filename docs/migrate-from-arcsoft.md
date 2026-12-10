# 从虹软 ArcFace 迁移到 SOYA Face SDK

适用于在瑞芯微 RK3566 / RK3568 / RK3576 / RK3572 安卓设备上使用虹软 ArcFace（含 V5.0）的项目。下面按虹软 Demo 里的常用调用逐项对应。

## 接口对应

| 虹软 ArcFace 常用调用 | SOYA Face SDK | 说明 |
|---|---|---|
| `FaceEngine.activeOnline(...)` | `LicenseManager.activeOnLine(code, cb)` | 联网激活一次，之后离线可用 |
| `faceEngine.init(...)`（检测模式、最大人脸数、最小人脸比例） | `FaceEngine.init(ctx)` + `setMaxFaceNum(n)` + `setMinFaceSize(px)` | 芯片和模型自动选择，不用传掩码 |
| `detectFaces` + `process` + `extractFaceFeature` + `searchFaceFeature` | `detectAndRecognize(ctx, nv21, w, h, rotation, threshold)` | 一次调用完成检测、跟踪、质量判断、特征和 1:N 检索，返回 `FaceInfo` 列表 |
| `registerFaceFeature` / `removeFaceFeature` | `registerFaceWithCode(ctx, imagePath, faceId)` / `unregisterFace(faceId)` | 用照片注册，特征库由 SDK 本地管理 |
| `imageQualityDetect` | `FaceInfo.getQualityScore()` / `getImageQuality(ctx, path)` | 分数已按现场抓拍对齐过分布，原来"≥0.6 才能注册"的门槛可沿用 |
| `getLiveness` | 内置可选活体，`setLivenessThreshold` | 每帧判定，同一轨迹攒够确认帧数的真人帧即通过 |
| 注册前用识别查重 | `searchImage(ctx, path)` → `isMatch(0.5)` | 静态图 1:N 查询 |
| `unInit` | `release()` | |

## 阈值换算

虹软推荐阈值 0.8，换算到我们的分数尺度约 0.477。迁移时直接用我们的推荐值：

- 几百人底库：0.45–0.48
- 几千人以上底库：0.48–0.50

另有默认的"分差门槛"0.08：第一名必须比第二名高出 0.08 才给出身份，长得像的两个人不会随便认成其中一个。

## 迁移步骤

1. 申请试用码，把 AAR 放进 `app/libs`，`abiFilters 'arm64-v8a'`。
2. 激活改成 `activeOnLine`。
3. 把检测、提特征、比对几步合成一次 `detectAndRecognize`；判断成功用 `faceId` 非空且分数 ≥ 阈值。
4. 人员库：两家的特征不能互通，按注册照重新注册即可（SDK 每人约 0.3 秒）。
5. 在现场跑一天，对比认对率和误识，有问题直接找我们的工程师。

## 差异提醒

- 我们的特征库由 SDK 按照片管理，不提供导出特征给服务器自己比对的接口；需要这种用法的项目可以联系我们定制。
- 预览帧要求 NV21，推荐先居中裁成正方形再送入，详见 [quickstart.md](quickstart.md)。

迁移中遇到问题：电话 / 微信 13318843949，邮箱 sanxian.li@qq.com。
