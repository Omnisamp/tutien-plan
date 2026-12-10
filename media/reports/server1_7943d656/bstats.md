# Kênh Báo Cáo Plugin: bStats (server1_7943d656)

- **Mã kênh (Unit ID)**: `bstats`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Thư mục cấu hình đo lường và thống kê hệ thống (Telemetry / Metrics) - không phải plugin JAR độc lập
- **Trạng thái**: Chỉ tồn tại ở mức tên thư mục trong chỉ mục snapshot (plugin_dir_only), thiếu tệp cấu hình thực tế trong bản snapshot cục bộ nên không xác minh được trạng thái bật/tắt toàn cục của bStats.

## 1. Vai Trò & Tóm Tắt
bStats trên server1_7943d656 được ghi nhận ở dạng plugin_dir_only (chỉ có tên thư mục trong danh sách plugin_dirs_all của snapshot_index.json, không có file JAR và không có file cấu hình nào được trích xuất). Đây là thư mục hệ thống dùng để lưu cấu hình tắt/mở gửi số liệu thống kê ẩn danh cho các plugin khác có tích hợp thư viện bStats, không phải plugin gameplay.

## 2. Dùng Cho Việc Gì Trong Gameplay
bStats hoàn toàn không phục vụ tính năng gameplay, không tác động tới cơ chế Tu Tiên hay MMORPG của người chơi. Đây chỉ là thư mục dữ liệu dùng chung cho bộ đo lường ẩn danh (plugin telemetry/metrics) của các plugin cài trên server, giúp tác giả plugin thống kê phiên bản Minecraft/Purpur, phiên bản Java, số lượng người chơi online và mức độ sử dụng plugin.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Trạng thái trích xuất thực tế: kind là plugin_dir_only, jar_name là null, jar_descriptor là null, dir_report là null, sample_files rỗng, special_summary rỗng và config_excerpts rỗng.
- Trong snapshot_index.json tại server1_7943d656, tên bStats có mặt trong danh sách plugin_dirs_all (dòng 136), nhưng thư mục plugins/bStats không tồn tại trên ổ đĩa trong bản snapshot cục bộ nên không đọc được nội dung config.txt bên trong.
- Không có tính năng, vật phẩm, menu hay cơ chế trò chơi nào được cấu hình trực tiếp trong dữ liệu bStats trích xuất.

## 4. Lệnh & Quyền Chính
- Không có lệnh hoặc quyền (permission) nào được khai báo vì bStats không có file JAR riêng (jar_descriptor: null) và không có tệp cấu hình mẫu nào trong snapshot.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương (crates), tỷ lệ rơi đồ, giao diện menu, lệnh, thế giới, quái vật hay cửa hàng (shop) nào thuộc về bStats trong dữ liệu cấu hình thực tế.

## 6. Liên Kết Hệ Sinh Thái Plugin
- bStats hoạt động như thư mục cấu hình dùng chung cho các plugin nhúng (shade) thư viện bStats Metrics trên server Purpur 1.21.11.
- Các plugin trên server1_7943d656 có cấu hình bật gửi metrics hoặc bStats được ghi nhận trong dữ liệu facts gồm: LagFixer (plugins/LagFixer/config.yml đặt bStats: true), NBTAPI (plugins/NBTAPI/config.yml đặt bStats.enabled: true), VoidGen (plugins/VoidGen/settings.yml đặt enable_metrics: 'yes'), và ProtocolLib (plugins/ProtocolLib/config.yml đặt global.metrics: true).
- Ngoài ra, AxAPI dùng hệ thống metrics riêng tại plugins/AxAPI/metrics.yml (gửi tới metrics.artillex-studios.com) chứ không dùng chung thư mục bStats.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Khoảng trống dữ liệu audit: thư mục /root/omnisamp/is7mc_audit/snapshots/server1_7943d656/plugins/bStats không có mặt trên đĩa cục bộ và config_excerpts rỗng hoàn toàn. Thông thường bStats lưu tệp plugins/bStats/config.txt (đuôi .txt chứ không phải .yml), nên nhiều khả năng bộ thu thập snapshot đã bỏ qua tệp này. Do đó, chưa thể xác nhận cấu hình tổng (enabled=true hay false) đang áp dụng trên server gốc.
- Hành vi gửi dữ liệu ra ngoài (outbound HTTP): nhiều plugin đang bật cờ gửi metrics (LagFixer, NBTAPI, VoidGen, ProtocolLib). Nếu config.txt trên server thật không đặt enabled=false, server sẽ định kỳ gửi thống kê ẩn danh bất đồng bộ (async) ra ngoài internet tới bstats.org. Tác vụ này chạy async nên hầu như không ảnh hưởng TPS, nhưng nếu firewall chặn kết nối ngoài hoặc DNS chậm có thể phát sinh cảnh báo log khi khởi động hoặc theo chu kỳ.
- Lưu ý khi sao chép hoặc đóng gói server: vì bStats không có JAR và không lưu tiến trình người chơi, việc xóa hoặc tắt bStats không gây mất dữ liệu gameplay. Khi nhân bản (clone) server từ bản mẫu, cần xóa hoặc tạo mới tệp plugins/bStats/config.txt để tránh nhiều server dùng chung một serverUuid định danh thống kê.
