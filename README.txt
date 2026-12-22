WORKSPACE HUB · PHIÊN BẢN HTML TÍCH HỢP THỬ NGHIỆM

CẤU TRÚC
- index.html                 : Cổng Workspace Hub + điều hướng + giao diện đăng nhập thử nghiệm
- anesthesia/index.html     : Phiếu Theo Dõi Gây Mê Điện Tử (giữ nguyên file nguồn)
- analytics/index.html      : Anesthesia Analytics (phân hệ thống kê)

CHẠY THỬ
1. Giải nén toàn bộ thư mục Workspace-Hub.
2. Mở bằng web server cùng origin (khuyến nghị IIS trên Windows Server).
3. Truy cập /Workspace-Hub/index.html.
4. Đăng nhập thử nghiệm: nhập tên bất kỳ; mật khẩu không được xác thực ở phiên bản HTML này.
5. Mở Phiếu Gây Mê, lưu hồ sơ; sau đó mở Thống kê gây mê và bấm Làm mới dữ liệu.

LƯU Ý KỸ THUẬT / BẢO MẬT
- Hai module được phục vụ cùng origin để dùng chung IndexedDB OR_Anesthesia_Record_DB / patientRecords_v2.
- Analytics chỉ đọc hồ sơ; không ghi/sửa/xóa dữ liệu nguồn.
- Cổng đăng nhập hiện chỉ là giao diện điều hướng demo, không phải xác thực an toàn.
- Trước khi triển khai sử dụng thật trong bệnh viện cần tích hợp ASP.NET Core Identity/AD hoặc cơ chế xác thực được bệnh viện phê duyệt, HTTPS, phân quyền, audit log, chính sách phiên và lưu trữ tập trung/backup theo quy định.
- Dữ liệu lưu bằng IndexedDB vẫn nằm trên từng trình duyệt/máy; chưa phải dữ liệu dùng chung toàn bệnh viện.
