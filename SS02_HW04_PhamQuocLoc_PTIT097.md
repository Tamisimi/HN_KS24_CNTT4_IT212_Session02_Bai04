# BÀI 4: Phân tích & Lựa chọn (Liêm chính học thuật và Kiểm chứng đầu ra)

**Phương án A:** Sao chép nguyên văn code AI, dựa vào kết quả kiểm thử tự động.  
**Phương án B:** Nhận ra vấn đề của `double`, tra cứu tài liệu, yêu cầu AI sửa dùng `BigDecimal`, tự kiểm thử.  
**Phương án C:** Chỉ đổi sang `float` để tiết kiệm bộ nhớ, không tra cứu thêm.

### Đáp án: B

### Phân tích và lý do lựa chọn:

Phương án **B** thể hiện đúng nhất trách nhiệm học thuật và tư duy "kiểm duyệt viên" (Reviewer) của một lập trình viên chuyên nghiệp theo Lesson 5.

**Lý do chọn B:**
- Nhận thức được hạn chế nghiêm trọng của `double` trong tính toán tài chính (floating-point precision error).
- Chủ động tra cứu tài liệu chính thức của Java và sử dụng `BigDecimal` – giải pháp chuẩn cho các phép tính tiền tệ.
- Thiết kế prompt mới để AI tối ưu code và tự viết test case kiểm chứng → thể hiện tinh thần kiểm tra, xác minh đầu ra của AI thay vì tin tưởng mù quáng.
- Đảm bảo tính chính xác, tránh sai số tích lũy có thể gây thiệt hại thực tế.

Đây là cách tiếp cận có liêm chính học thuật cao và rèn luyện kỹ năng quan trọng trong phát triển phần mềm.

### Nhược điểm của các phương án còn lại:

- **Phương án A**: Vi phạm liêm chính học thuật khi sao chép mà không kiểm chứng. Dù kiểm thử tự động có thể qua với dữ liệu đơn giản, code vẫn tiềm ẩn lỗi nghiêm trọng với dữ liệu thực tế. Thể hiện tư duy ỷ lại vào AI mà không có trách nhiệm.

- **Phương án C**: Sai về kỹ thuật và thiếu trách nhiệm. Việc đổi sang `float` không giải quyết vấn đề sai số (thậm chí còn tệ hơn), chỉ mang tính tạm bợ. Không chịu tra cứu tài liệu là hành vi học tập kém, không phù hợp với tiêu chuẩn lập trình chuyên nghiệp.

**Kết luận:** Một Augmented Developer phải là người kiểm soát chất lượng code, không phải người sao chép thụ động. Phương án B thể hiện rõ nhất tinh thần này.
