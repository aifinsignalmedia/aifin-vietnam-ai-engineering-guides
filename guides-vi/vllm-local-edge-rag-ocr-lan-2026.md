# Triển khai vLLM và Local Edge RAG kết hợp OCR hóa đơn trong mạng LAN doanh nghiệp (2026)

Khi triển khai trợ lý AI tra cứu hợp đồng, quy chế và hóa đơn VAT cho doanh nghiệp Việt quy mô từ 50 nhân sự trở lên, hai rào cản lớn nhất mà đội ngũ kỹ thuật gặp phải là chi phí token API tăng nhanh theo độ dài ngữ cảnh và yêu cầu bảo mật dữ liệu nội bộ theo Nghị định 13/2023/NĐ-CP.

## 1. Vì sao vLLM là lựa chọn tiêu chuẩn cho Local AI Server?
Nhờ cơ chế quản lý bộ nhớ **PagedAttention** và xử lý lô liên tục (Continuous Batching), `vLLM` giúp giảm phân mảnh VRAM và phục vụ hàng chục phiên hỏi đáp đồng thời ổn định trên máy chủ gắn 1–2 GPU `24–48 GB VRAM`.

## 2. Quy trình 4 bước kết hợp OCR + Hybrid Search + Reranker
1. **Bóc tách tài liệu (IDP/OCR):** Chuyển hóa đơn PDF quét ảnh và hợp đồng sang Markdown giữ nguyên cấu trúc bảng biểu, tránh vỡ số liệu thuế suất và thành tiền.
2. **Phân đoạn theo ngữ nghĩa (Semantic Chunking):** Gắn metadata bắt buộc gồm tên tệp, mã phòng ban, số trang và ngày ban hành.
3. **Truy hồi lai (Hybrid Search):** Kết hợp tìm kiếm từ khóa BM25 (bắt chuẩn mã sản phẩm, mã số thuế, số điều khoản) cùng Vector Embedding tiếng Việt.
4. **Kiểm soát quyền truy cập (RBAC) và trích dẫn bắt buộc:** Mọi câu trả lời đều phải gắn rõ số trang tài liệu nguồn để nhân sự kiểm chứng tức thì.

## 3. Đối chiếu chi phí và tài liệu kiến trúc tham khảo
Đội ngũ kỹ sư tại [AIFIN Company Global](https://www.aifincompany.vn/) đã tổng hợp chi tiết bảng so sánh khấu hao phần cứng, cấu hình GPU và lộ trình chạy thử PoC 14 ngày trong bài phân tích [vLLM và Local AI Server cho doanh nghiệp Việt 2026](https://www.aifincompany.vn/hoat-dong/vllm-va-local-ai-server-cho-doanh-nghiep-viet-2026), bài hướng dẫn [RAG là gì và cách dựng kho tri thức AI bảo mật 2026](https://www.aifincompany.vn/hoat-dong/rag-la-gi-cach-dung-kho-tri-thuc-ai-bao-mat-2026), cùng thông số sản phẩm tại [https://www.aifincompany.vn/san-pham/ai-agent](https://www.aifincompany.vn/san-pham/ai-agent).
