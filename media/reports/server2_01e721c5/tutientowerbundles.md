# Kênh Báo Cáo Plugin: TuTienTowerBundles (server2_01e721c5)

- **Mã kênh (Unit ID)**: `tutientowerbundles`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Hệ thống Leo Tháp TuTien - Thư mục plugin rỗng, không hoạt động
- **Trạng thái**: Thư mục rỗng - Không có JAR và không có cấu hình, không hoạt động

## 1. Vai Trò & Tóm Tắt
TuTienTowerBundles trên server2_01e721c5 chỉ là một thư mục plugin rỗng thuộc loại plugin_dir_only, không có file JAR, không có descriptor và chứa 0 tệp tin, 0 byte, nên không hoạt động trong gameplay.

## 2. Dùng Cho Việc Gì Trong Gameplay
Dựa trên dữ liệu trích xuất thực tế và hồ sơ audit tại /root/omnisamp/is7mc_audit/facts/server2_01e721c5/per_plugin/tutientowerbundles.json, TuTienTowerBundles chỉ tồn tại dưới dạng một thư mục rỗng mang trạng thái plugin_dir_only, hoàn toàn không có file JAR và không có bất kỳ tệp cấu hình nào. Vì vậy, plugin này hiện không đóng vai trò vận hành nào trong gameplay thực tế của server TuTien Skyblock trên cụm server2_01e721c5. Xét theo quy ước đặt tên của bộ plugin TuTien trên máy chủ, đây nhiều khả năng là thư mục còn sót lại của một module gói quà hoặc gói trang bị Leo Tháp cũ chưa từng được cài đặt hoàn chỉnh hoặc đã bị gỡ bỏ trước thời điểm chụp snapshot.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Không có tính năng nào được cấu hình: dir_report ghi nhận total_files_seen bằng 0, total_bytes_seen bằng 0, ext_counts rỗng và downloaded_count bằng 0.
- Không có tệp .jar đi kèm do jar_name là null, jar_descriptor là null và kind là plugin_dir_only, nên plugin không được nạp trên server Purpur 1.21.11.

## 4. Lệnh & Quyền Chính
- Không ghi nhận lệnh hay permission nào vì không có file JAR, không có plugin.yml hoặc paper-plugin.yml, và không có tệp cấu hình nào trong thư mục TuTienTowerBundles.
- Đã kiểm tra chéo toàn bộ snapshot server2_01e721c5 gồm DeluxeMenus, MythicMobs, TuTienCore, TuTienEvents và TuTienTowerGear: không phát hiện lệnh, permission hay placeholder nào gọi đến TuTienTowerBundles.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương, tỷ lệ rơi, menu, lệnh, thế giới, quái vật hay shop nào được cấu hình vì config_excerpts hoàn toàn rỗng và thư mục plugins/TuTienTowerBundles không chứa bất kỳ tệp dữ liệu nào.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Không ghi nhận bất kỳ tích hợp thực tế nào trỏ tới TuTienTowerBundles trong dữ liệu cấu hình của server2_01e721c5.
- Hoạt động Leo Tháp hiện tại trên server2_01e721c5 đang chạy qua các plugin khác có dữ liệu thực tế: TuTienTowerGear có config.yml và weapon-combat.yml được MythicMobs gọi qua lệnh tutientowergear:thapgear, TuTienEvents có mục tower trong config.yml, và TuTienCore có tower-medicine.yml. Các plugin này không phụ thuộc vào TuTienTowerBundles.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Trạng thái thực tế trong snapshot: file snapshot_index.json và server2_01e721c5_plugin_manifest.json ghi nhận plugin_dir là TuTienTowerBundles với total_files_seen bằng 0, total_bytes_seen bằng 0, downloaded_count bằng 0, jar_name là null và errors rỗng. Do không có tệp nào bên trong, thư mục plugins/TuTienTowerBundles cũng không tồn tại tệp con nào trên bản sao snapshot.
- Rủi ro nhầm lẫn khi vận hành và đóng gói: việc giữ lại một thư mục plugin rỗng trên máy chủ gốc dễ khiến quản trị viên hoặc kịch bản kiểm tra tự động hiểu nhầm rằng đây là một tính năng Leo Tháp đang chạy, gây nhiễu báo cáo kiểm toán hệ thống.
- Khuyến nghị xử lý: kiểm tra lại trực tiếp trên máy chủ gốc xem TuTienTowerBundles có phải thư mục thừa sau khi gỡ plugin cũ hoặc đã được thay thế bằng TuTienTowerGear hay không. Nếu không còn sử dụng, nên xóa bỏ thư mục rỗng này để giữ cấu trúc thư mục plugins sạch sẽ trước khi đóng gói hoặc nâng cấp.
