# Kênh Báo Cáo Plugin: maven-status (server2_01e721c5)

- **Mã kênh (Unit ID)**: `maven-status`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Thư mục tồn dư, không phải plugin hoạt động
- **Trạng thái**: Thư mục tồn dư (plugin_dir_only) - không có file JAR, bị loại trừ khỏi snapshot cục bộ

## 1. Vai Trò & Tóm Tắt
maven-status trên server2_01e721c5 (Purpur 1.21.11, phiên bản hiện tại 1.21.11-170-4ca6916) không phải là một plugin Minecraft hoạt động mà chỉ là một thư mục tồn dư dạng plugin_dir_only trong thư mục plugins của máy chủ gốc. Dữ liệu trích xuất cho thấy jar_name là null, jar_descriptor là null, dir_report là null, không có tệp cấu hình YAML hay JSON nào. Theo quy ước của Apache Maven, đây nhiều khả năng là thư mục trung gian của quá trình biên dịch Java bị sao chép nhầm vào plugins khi triển khai.

## 2. Dùng Cho Việc Gì Trong Gameplay
Không có chức năng gameplay nào trên server TuTien Skyblock. Người chơi và quản trị viên không thể tương tác với maven-status qua lệnh, menu, hộp thoại, NPC, vật phẩm, rương thưởng hay cửa hàng. Thành phần này không đóng góp tính năng nào cho hệ thống TuTien, SuperiorSkyblock2, Turtle hay Rozen.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Không có tệp cấu hình nào được ghi nhận trong dữ liệu snapshot: config_excerpts rỗng, special_summary rỗng, sample_files rỗng.
- Trong snapshots/server2_01e721c5/snapshot_index.json (dòng 254), maven-status chỉ xuất hiện dưới dạng tên thư mục trong danh sách plugin_dirs_all và không có tệp .jar tương ứng trong plugin_jars_all.
- Trong tools/fetch_configs_and_facts.py (dòng 40), maven-status nằm trong tập loại trừ SKIP_PLUGIN_DIRS cùng với bStats, FancyAnalytics, faststats, PluginMetrics, pStats, update và Updater, nên thư mục /root/omnisamp/is7mc_audit/snapshots/server2_01e721c5/plugins/maven-status không được tải về đĩa cục bộ.
- Trong bằng chứng kiểm kê trước đó tại repos/TuTienCore/docs/server-dossiers/2026-10-28/evidence/minerua/inventory.json (dòng 561-565), mục maven-status đã được ghi nhận là một thư mục (is_directory: true, size: 35) nằm trong plugins.

## 4. Lệnh & Quyền Chính
- Không có lệnh nào được đăng ký vì không tồn tại file JAR hay mô tả plugin (plugin.yml hoặc paper-plugin.yml).
- Không có quyền hạn (permission node) nào được khai báo hay sử dụng.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương thưởng, tỷ lệ rơi, menu GUI, thế giới, quái vật hay cửa hàng nào thuộc về maven-status.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Không có kết nối hay tích hợp trực tiếp nào với SuperiorSkyblock2, TuTienCore, MMOItems, MMOCore, MythicMobs, Turtle hay Rozen.
- Theo quy ước đặt tên của Apache Maven, thư mục maven-status thường do maven-compiler-plugin sinh ra trong thư mục target khi biên dịch Java, nên đây nhiều khả năng là dấu vết chép nhầm từ quá trình build một plugin tự viết, không phải thư viện hay API phục vụ plugin khác.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu dữ liệu kiểm tra bên trong thư mục trên bản snapshot cục bộ: do tools/fetch_configs_and_facts.py bỏ qua maven-status trong SKIP_PLUGIN_DIRS, thư mục plugins/maven-status không tồn tại trên đĩa cục bộ để kiểm chứng các tệp con bên trong.
- Tồn dư rác triển khai (deployment clutter): việc thư mục mang tên maven-status nằm trong plugins cho thấy quy trình deploy trước đây từng sao chép nhầm đầu ra build Maven vào thư mục plugin của server.
- Ảnh hưởng hiệu năng và bảo mật: Purpur 1.21.11 chỉ nạp các tệp .jar hợp lệ trong plugins, nên một thư mục không có JAR như maven-status không được nạp làm plugin và không ảnh hưởng đến TPS. Không phát hiện mật khẩu, API key hay token bí mật nào trong dữ liệu đã kiểm tra.
- Khuyến nghị xử lý: kiểm tra nhanh trên máy chủ gốc để đảm bảo không có script nào đọc tệp trong plugins/maven-status, sau đó xóa bỏ thư mục này khi dọn dẹp server hoặc đóng gói lại môi trường sạch sẽ.
