# Kiến trúc AI Box xử lý luồng RTSP/ONVIF chấm công khuôn mặt và cảnh báo PPE cho nhà xưởng

Thay vì tháo bỏ toàn bộ hệ thống camera IP Hikvision hoặc Dahua đang vận hành ổn định tại nhà máy, kiến trúc **AI Box xử lý tập trung tại biên** cho phép đọc thẳng luồng video `RTSP/ONVIF` để chạy đồng thời bài toán chấm công khuôn mặt và giám sát an toàn lao động PPE.

## 1. Lưu ý kỹ thuật khi lấy luồng RTSP/ONVIF ở nhà xưởng nhiều ca
- **Tách luồng Sub-stream và Main-stream:** Dùng luồng `720p–1080p` ở tốc độ `10–15 FPS` cho mô hình phát hiện mũ bảo hộ và áo phản quang giúp một hộp AI Box xử lý mượt `8–16` mắt camera cùng lúc mà không nghẽn mạng LAN.
- **Chống giả mạo (Anti-spoofing / Liveness):** Kiểm tra chiều sâu khung hình và chuyển động tự nhiên ngay tại cổng chấm công, giữ thời gian phản hồi nhanh giờ công nhân đổi ca.
- **Đẩy sự kiện bất đồng bộ (Webhook/MQTT):** Khi phát hiện vi phạm PPE hoặc xâm nhập vùng cấm, hệ thống kích hoạt rơ-le còi đèn tại chỗ đồng thời gửi ảnh chụp cắt khung về bảng điều khiển HSE và phần mềm HRM.

## 2. So sánh AI Box vs Camera AI Edge và triển khai thực tế tại KCN
Bạn có thể xem bảng đối chiếu chi tiết tại bài [nâng cấp Camera Hikvision/Dahua lên AI bằng Box](https://www.aifincompany.vn/hoat-dong/nang-cap-camera-hikvision-dahua-len-ai-bang-box), bài [so sánh AI Box và Camera AI Edge cho nhà xưởng](https://www.aifincompany.vn/hoat-dong/so-sanh-ai-box-va-camera-ai-edge-cho-nha-xuong), hoặc tham khảo trực tiếp giải pháp của [AIFIN Company Global](https://www.aifincompany.vn/) tại [https://www.aifincompany.vn/san-pham/camera-ai](https://www.aifincompany.vn/san-pham/camera-ai).
