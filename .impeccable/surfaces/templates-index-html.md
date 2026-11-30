---
version: 1
slug: "templates-index-html"
primary_target: "templates/index.html"
related_targets: []
---

# Bảng điều hành gia sư

Scope: Màn hình làm việc chính cho gia sư cá nhân; chế độ Operate. Người dùng cần xem lịch tháng, cập nhật buổi học và chốt học phí mà không phải nhảy qua các khối chức năng rời rạc. Giữ nguyên API, dữ liệu, đăng nhập, FullCalendar, phiếu gộp và VietQR.

## Direction contract

THESIS: “Hồ sơ Gia sư” là một bàn làm việc liền mạch, lấy lịch làm trung tâm và từ chối kiểu dashboard Bootstrap gồm nhiều card trắng rời rạc ngang hàng.

OWN-WORLD: Nền giấy ngà, mực than đậm, xanh hồ sơ làm màu thao tác, đỏ san hô và vàng làm điểm nhấn. Rail tối, tab chỉ mục, đường kẻ graphite và nhãn trạng thái phẳng tạo cảm giác hồ sơ học tập hiện đại.

STORY: Trong vài giây người dùng biết tháng hiện tại, việc hôm nay và doanh thu đã đạt; sau đó thêm hoặc đổi buổi ngay trên lịch, mở đúng hồ sơ học sinh, rồi tạo một phiếu học phí minh bạch kèm VietQR.

FIRST VIEWPORT: Rail tối hẹp ở trái; thanh tiêu đề và dải số liệu liền mạch ở trên; lịch tháng chiếm phần lớn trung tâm; inspector bên phải chứa hôm nay, học sinh đang chọn và nút chốt học phí. Hành động chính nằm sát ngữ cảnh, không dồn vào một biểu mẫu dài cố định.

FORM: Hướng “Hồ sơ Gia sư”, vị trí 5 trong danh sách cấu trúc đã xếp; seed:a0c726e30dfdeea9. Chuyển cảnh tab ngắn, trạng thái đổi tại chỗ và màu học sinh xuyên suốt từ hồ sơ đến lịch và phiếu.

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance

Unresolved decisions: Không có. Bản dựng giữ tên mục và luồng nghiệp vụ quen thuộc nhưng được phép thay toàn bộ bố cục, typography và component chrome.
