# Luật Sở Hữu Trí Tuệ — Agent Skills Suite

Bộ 25 kỹ năng (skills) hỗ trợ thực hành **Luật Sở hữu trí tuệ** và **học tập, ôn thi ngành Luật** dành cho AI coding/legal agents.

## Cấu trúc thư mục

Toàn bộ kỹ năng được lưu trong thư mục [`skills/`](./skills):

### 1. Bộ 12 kỹ năng Sở hữu trí tuệ (Intellectual Property)

| Skill | Mô tả |
| --- | --- |
| `cease-desist` | Soạn thảo thư khuyến cáo / yêu cầu chấm dứt hành vi xâm phạm (send mode) hoặc phân loại, đề xuất hướng xử lý khi nhận được thư C&D (receive mode). |
| `clearance` | Rà soát sơ bộ khả năng đăng ký nhãn hiệu (knockout & similar-marks check), lập danh sách rủi ro tương tự gây nhầm lẫn. |
| `fto-triage` | Đánh giá sơ bộ tự do hoạt động (Freedom-to-Operate triage) đối với sáng chế có khả năng cản trở. |
| `infringement-triage` | Phân loại và đánh giá sơ bộ dấu hiệu xâm phạm quyền SHTT (nhãn hiệu, quyền tác giả, sáng chế, bí mật kinh doanh). |
| `invention-intake` | Sàng lọc sơ bộ bản mô tả sáng chế (tính mới, trình độ sáng tạo, khả năng áp dụng công nghiệp, thời hạn). |
| `ip-clause-review` | Rà soát điều khoản SHTT trong hợp đồng (chuyển nhượng, sở hữu, li-xăng, cam đoan, bồi thường). |
| `ip-cold-start-interview` | Phỏng vấn khởi tạo hồ sơ thực hành SHTT và cấu hình dự án (kèm `profile/CLAUDE.md`). |
| `ip-customize` | Tùy chỉnh từng phần hồ sơ thực hành SHTT mà không cần chạy lại toàn bộ phỏng vấn khởi tạo. |
| `matter-workspace` | Quản lý không gian làm việc tách biệt theo từng hồ sơ/khách hàng. |
| `oss-review` | Kiểm tra tuân thủ giấy phép mã nguồn mở (copyleft, tương thích giấy phép, SBOM). |
| `portfolio` | Theo dõi danh mục tài sản SHTT (đăng ký, gia hạn, phí duy trì, tuyên bố sử dụng). |
| `takedown` | Soạn thông báo gỡ bỏ nội dung vi phạm bản quyền (DMCA §512(c)(3)), xử lý thông báo nhận được hoặc soạn phản hồi (§512(g)(3)). |

### 2. Bộ 13 kỹ năng hỗ trợ học Luật (Law Student)

| Skill | Mô tả |
| --- | --- |
| `bar-prep-questions` | Luyện câu hỏi trắc nghiệm và tự luận theo môn yếu, theo dõi các lỗi hay gặp. |
| `case-brief` | Tóm tắt án lệ / bản án theo cấu trúc chuẩn. |
| `cold-call-prep` | Chuẩn bị hỏi-đáp Socratic trước giờ lên lớp. |
| `cold-start-interview` | Khởi tạo hồ sơ học tập (môn học, phong cách học, tài liệu gốc). |
| `customize` | Cập nhật nhanh thông tin hồ sơ học tập. |
| `exam-forecast` | Phân tích đề thi các năm trước để nhận diện trọng tâm và bẫy thường gặp. |
| `flashcards` | Tạo và ôn tập thẻ ghi nhớ quy định pháp luật theo phương pháp Leitner. |
| `irac-practice` | Chấm và nhận xét bài luận theo cấu trúc IRAC. |
| `legal-writing` | Góp ý cấu trúc, chiều sâu lập luận và trích dẫn cho bài viết pháp lý. |
| `outline-builder` | Xây dựng khung đề cương ôn tập từ bài giảng và giáo trình. |
| `session` | Chạy phiên luyện tập tập trung theo số lượng câu hỏi cố định. |
| `socratic-drill` | Luyện hỏi-đáp phản biện theo phương pháp Socratic. |
| `study-plan` | Lập và điều chỉnh kế hoạch ôn thi dài hạn theo tiến độ thực tế. |

## Cách sử dụng

Sao chép các thư mục skill trong `skills/` vào thư mục cấu hình skills của agent (ví dụ `~/.gemini/config/skills/`).
