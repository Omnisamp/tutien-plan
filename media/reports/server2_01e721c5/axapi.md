# Kênh Báo Cáo Plugin: AxAPI (server2_01e721c5)

- **Mã kênh (Unit ID)**: `axapi`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Thư viện nền tảng và API dùng chung (Artillex Studios)
- **Trạng thái**: Hoạt động ở dạng thư mục dữ liệu dùng chung (chỉ có metrics.yml và thư mục libraries, không có JAR độc lập)

## 1. Vai Trò & Tóm Tắt
AxAPI là thư mục dữ liệu dùng chung của thư viện nền tảng thuộc hệ sinh thái Artillex Studios trên server TuTien Skyblock (Purpur 1.21.11). Trên snapshot server2_01e721c5, AxAPI chỉ tồn tại ở dạng thư mục dữ liệu (plugin_dir_only) mà không có file JAR độc lập.

## 2. Dùng Cho Việc Gì Trong Gameplay
AxAPI không trực tiếp tạo ra tính năng gameplay cho người chơi (không có vật phẩm, rương, menu, shop, quái hay thế giới riêng). Vai trò của nó là tầng thư viện hạ tầng giúp các plugin thuộc bộ Artillex Studios như AxVaults (kho đồ người chơi), AxKoth (sự kiện chiếm điểm PvP) và AxInventoryRestore (khôi phục túi đồ) vận hành ổn định trên Purpur 1.21.11, đồng thời quản lý thư viện phụ thuộc và gửi thống kê hệ thống.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Thu thập số liệu thống kê ẩn danh (metrics) trong file plugins/AxAPI/metrics.yml với tùy chọn enabled: true, gửi dữ liệu phiên bản server, phiên bản Java và thông tin sử dụng plugin về hệ thống https://metrics.artillex-studios.com/.
- Mã định danh server-uuid đã được khởi tạo sẵn trong plugins/AxAPI/metrics.yml để phục vụ thống kê ẩn danh cho bộ plugin Artillex Studios.
- Thư mục plugins/AxAPI/libraries được ghi nhận trong skipped_summary (số lượng: 1), đây là nơi chứa các thư viện runtime mà AxAPI tải hoặc giải nén khi khởi động server (đã bị bỏ qua khi trích xuất snapshot).

## 4. Lệnh & Quyền Chính
- Không có file mô tả JAR (jar_descriptor: null) hoặc file cấu hình lệnh/quyền hạn nào trong thư mục plugins/AxAPI. Trong dữ liệu trích xuất không ghi nhận lệnh hay permission riêng cho AxAPI.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương (crate), tỷ lệ, menu, cửa hàng, quái vật hay thế giới nào được cấu hình trong plugins/AxAPI. Thư mục chỉ chứa duy nhất 1 file cấu hình được tải xuống là plugins/AxAPI/metrics.yml (436 bytes) và 1 thư mục plugins/AxAPI/libraries bị bỏ qua khi đóng gói snapshot.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Trên snapshot server2_01e721c5 có sự hiện diện của 3 thư mục plugin khác cùng hệ sinh thái Artillex Studios gồm AxInventoryRestore, AxKoth và AxVaults. Đây là các plugin sử dụng thư viện AxAPI được nhúng (shaded) bên trong file JAR của chúng và cùng chia sẻ thư mục dữ liệu plugins/AxAPI để lưu metrics.yml và thư mục libraries.
- Không ghi nhận file JAR riêng biệt của AxAPI (jar_name: null, kind: plugin_dir_only), cho thấy AxAPI hoạt động dưới dạng thư viện tích hợp trong các plugin Ax* thay vì một plugin độc lập.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Chỉ có 1 file cấu hình (metrics.yml, 436 bytes) được trích xuất và thư mục plugins/AxAPI/libraries bị bỏ qua trong snapshot, do đó không thể kiểm tra trực tiếp danh sách và phiên bản các thư viện runtime nằm trong libraries.
- metrics.yml đang bật gửi dữ liệu ẩn danh (enabled: true) về máy chủ bên ngoài (metrics.artillex-studios.com). Dù ghi chú trong file cho biết việc này không ảnh hưởng hiệu năng, quản trị viên cần lưu ý nếu server yêu cầu hạn chế kết nối ra ngoài hoặc cần kiểm soát telemetry.
- Vì AxAPI không có file JAR độc lập trong snapshot (jar_name: null), mọi thay đổi hay cập nhật phiên bản AxAPI trên Purpur 1.21.11 phụ thuộc hoàn toàn vào phiên bản của các plugin Ax* đang cài đặt (AxInventoryRestore, AxKoth, AxVaults). Cần đảm bảo cả 3 plugin này dùng phiên bản tương thích đồng bộ để tránh xung đột thư viện trong plugins/AxAPI/libraries.
- Trong quá trình tái tạo hoặc dọn dẹp server (như chuyển hệ thống sang kiến trúc mới), không được xóa nhầm thư mục plugins/AxAPI khi vẫn còn sử dụng các plugin Artillex Studios, vì chúng sẽ tải lại thư viện vào libraries khi khởi động, gây chậm quá trình boot nếu mạng bị hạn chế.
