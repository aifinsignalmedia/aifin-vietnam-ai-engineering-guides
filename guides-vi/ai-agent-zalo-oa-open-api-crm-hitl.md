# Thiết kế luồng AI Agent kết nối Zalo OA Open API, đồng bộ CRM và cơ chế Human-in-the-Loop

Khác với chatbot kịch bản cứng chỉ đi theo nút bấm, một **AI Agent doanh nghiệp** chạy trên Zalo Official Account phải giải quyết trọn vẹn 3 bài toán kỹ thuật: quản lý cửa sổ tương tác `48` giờ của Zalo OA, gọi hàm tra cứu bảng giá và tồn kho sống từ CRM/ERP, và chuyển giao mượt sang nhân viên thật khi gặp ca ngoại lệ.

## 1. Kiến trúc 3 lớp chống sai giá và chống quá tải token
1. **Lớp Webhook và Hàng đợi (Queue):** Tiếp nhận sự kiện tin nhắn từ Zalo OA Open API, gom các tin nhắn ngắn liên tiếp của khách trong `3–5` giây thành một lượt hỏi duy nhất để tránh gọi mô hình trùng lặp.
2. **Lớp Tool Calling có kiểm soát (Structured Output / MCP):** Buộc AI Agent chỉ gọi API tra cứu giá và lịch trống từ nguồn dữ liệu chuẩn, tuyệt đối không tự sinh con số khuyến mãi ngoài danh mục.
3. **Lớp Human-in-the-Loop (HITL):** Tự động gắn cờ chuyển hội thoại kèm bản tóm tắt 3 dòng về nhóm kinh doanh khi khách hỏi chiết khấu dự án lớn hoặc khiếu nại bảo hành.

## 2. Tham khảo hướng dẫn tạo AI Agent Zalo OA và so sánh chi phí
Kỹ sư phần mềm của [AIFIN Company Global](https://www.aifincompany.vn/) đã bóc tách đầy đủ quy trình thực chiến tại [Hướng dẫn tạo AI Agent trên Zalo OA thực chiến](https://www.aifincompany.vn/hoat-dong/huong-dan-tao-ai-agent-tren-zalo-oa-thuc-chien), bài [so sánh AI Agent may đo và Chatbot SaaS 2026](https://www.aifincompany.vn/hoat-dong/so-sanh-ai-agent-may-do-va-chatbot-saas-2026), và trang giải pháp phần mềm tại [https://www.aifincompany.vn/san-pham/business-software](https://www.aifincompany.vn/san-pham/business-software).
