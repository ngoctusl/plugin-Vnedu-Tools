# plugin-Vnedu-Tools (v1.0.3)

Kho lưu trữ riêng các mô hình AI ONNX (Plugin AI) cho ứng dụng **VnEdu Tools DNT Mobile**.

## Danh sách 4 mô hình phát hành tại Release `models`
- `scrfd_10g_bnkps.onnx` (~16.1 MB FP32 SCRFD-10G), `w600k_mbf.onnx` (~6.5 MB FP16): Nhận diện khuôn mặt **Lite** (tự động tải khi cài app)
- `adaface_ir101_webface12m_fp16.onnx` (~87 MB FP16): Nhận diện khuôn mặt **Pro** (WebFace4M chuẩn nhất + ảnh mờ/xa)
- `ocr_det_v5.onnx` (~4.6 MB): Phát hiện dòng chữ OCR Offline (tự động tải khi cài app)
- `yolov11_phd_s.onnx` (~36.1 MB): Đếm sĩ số học sinh bằng Camera AI (tự động tải khi cài app)
- `modnet_portrait.onnx` (~25.9 MB FP32): Tách nền ảnh thẻ chân dung mịn từng sợi tóc (MODNet)
- `face_parsing.onnx` (~14.5 MB FP32): Phân tách 19 bộ phận khuôn mặt/tóc/cổ/áo cũ (SegFormer-B0 CelebAMask-HQ)
