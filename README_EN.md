# SOYA Face SDK · Offline Face Recognition SDK for Rockchip RK3566 / RK3568 / RK3576 / RK3572

On-device face detection, alignment, 512-d embedding, 1:N search, tracking, quality score and optional liveness, all running offline on the Rockchip NPU. Built for Android device makers: attendance, access control, health-check kiosks, face payment terminals, turnstiles. A drop-in alternative to commercial SDKs such as ArcSoft ArcFace, with a [migration guide](docs/migrate-from-arcsoft.md) (Chinese).

## Highlights

- MOQ 1 unit, from CNY 66 per device (volume tiers available).
- Free trial license, test on your own board before you buy. Engineers support you directly.
- Fully offline after one-time online activation. Face data never leaves the device.
- Auto chip detection: RK3566, RK3568, RK3576, RK3572 (RKNPU3).
- Delivered as Android AAR (arm64-v8a, Android 7.0+), Flutter plugin and a Java demo.

## Accuracy (internal offline benchmark, Dec 2026)

12,933 real-world kiosk captures, same RK3568 board, full SDK pipeline, single frame. True accept rate at FAR = 0.1%, gallery ≈ 6,500 identities:

| Scenario | SOYA Face 2.0 | Mainstream commercial SDK (V5.0) |
|---|---|---|
| All | **98.96%** | 98.62% |
| Head down | **90.07%** | 87.94% |
| Large yaw | **96.30%** | 94.44% |
| Small faces (25–40 px eye distance) | **95.24%** | 85.71% |

CPLFW (public cross-pose benchmark, 10-fold): **95.82%**. Methodology and limitations: [docs/benchmark.md](docs/benchmark.md).

## Performance (RK3568)

Detection ≈ 37 ms, alignment + recognition ≈ 35 ms (≈ 15 ms on RK3576). 5-hour soak on a 2 GB board without NPU errors.

## Contact

- Phone / WeChat: +86 133 1884 3949
- Email: sanxian.li@qq.com
- Web: [www.soya-ai.com](https://www.soya-ai.com/face-hero/?utm_source=github&utm_medium=readme_en&utm_campaign=face)

SOYA AI is a computer-vision and edge-AI company based in Guangzhou, China. Our in-house algorithms (face, dish, product recognition, kitchen monitoring, hand inspection, food-waste detection) run at 1,000+ customer sites across canteens, retail and food-safety supervision. Docs and samples only; the SDK binary and models are licensed per device.
