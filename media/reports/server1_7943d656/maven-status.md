# Kênh Báo Cáo Plugin: maven-status (server1_7943d656)

- **Mã kênh (Unit ID)**: `maven-status`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Thư mục rác từ quá trình build Maven (không phải plugin Minecraft độc lập)
- **Trạng thái**: Thư mục tồn dư không có JAR (plugin_dir_only, bị loại trừ khỏi snapshot cục bộ)

## 1. Vai Trò & Tóm Tắt
maven-status trên server1_7943d656 không phải là một plugin hoạt động mà chỉ là một thư mục tồn dư dạng plugin_dir_only (không có tệp JAR, không có cấu hình gameplay), bị công cụ thu thập snapshot bỏ qua do nằm trong danh sách SKIP_PLUGIN_DIRS.

## 2. Dùng Cho Việc Gì Trong Gameplay
Không có bất kỳ chức năng gameplay nào cho server Tu Tiên / MMORPG. Người chơi không thể tương tác với maven-status qua menu, lệnh, NPC, vật phẩm, rương thưởng, cửa hàng hay hệ thống nhiệm vụ. Thư mục này không đóng góp tính năng nào vào quá trình tu luyện, chiến đấu hay kinh tế trong game.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Theo facts/server1_7943d656/per_plugin/maven-status.json và facts/server1_7943d656_plugin_manifest.json, maven-status có trạng thái kind: plugin_dir_only, jar_name: null, jar_descriptor: null, dir_report: null, sample_files: [], special_summary: {}, config_excerpts: {}.
- Trong snapshots/server1_7943d656/snapshot_index.json (dòng 140), maven-status xuất hiện trong danh sách plugin_dirs_all của máy chủ nguồn, nhưng không có tệp .jar tương ứng trong plugin_jars_all.
- Trong bằng chứng kiểm kê trước đó tại repos/TuTienCore/docs/server-dossiers/2026-10-28/evidence/is7mc/inventory.json (dòng 227), mục maven-status được ghi nhận là một thư mục (is_directory: true, size: 4096) nằm trong thư mục plugins trên server.
- Trong công cụ thu thập tools/fetch_configs_and_facts.py (dòng 40), maven-status nằm trong danh sách loại trừ SKIP_PLUGIN_DIRS cùng với bStats, FancyAnalytics, faststats, PluginMetrics và pStats. Vì vậy thư mục /root/omnisamp/is7mc_audit/snapshots/server1_7943d656/plugins/maven-status không được tải về snapshot cục bộ và không tồn tại trên đĩa cục bộ.
- Không có tệp cấu hình YAML, JSON hay thông số vận hành nào của maven-status tồn tại trong bản trích xuất hiện tại.

## 4. Lệnh & Quyền Chính
- Không có lệnh (commands) hay quyền hạn (permissions) nào được ghi nhận trong dữ liệu trích xuất của server1_7943d656 (jar_name: null, jar_descriptor: null).
- Vì maven-status không có tệp JAR và không có descriptor (plugin.yml hoặc paper-plugin.yml), thành phần này không đăng ký bất kỳ lệnh nào cho người chơi hay quản trị viên trên Purpur 1.21.11.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm (items): Không có vật phẩm nào được khai báo trong dữ liệu cấu hình.
- Rương thưởng và tỷ lệ (crates, drop rates): Không có rương, gói thưởng hay bảng tỷ lệ nào.
- Giao diện menu (menus, GUI): Không có menu người chơi hay menu quản trị viên nào.
- Lệnh, thế giới, quái vật, cửa hàng (commands, worlds, mobs, shops): Không có lệnh, thế giới, quái vật hay cửa hàng nào được định nghĩa.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Không có tích hợp liên plugin hay phụ thuộc nào được khai báo vì không có jar_descriptor.
- Theo quy ước đặt tên chuẩn của hệ thống build Apache Maven (thư mục maven-status thường được maven-compiler-plugin sinh ra trong thư mục target khi biên dịch mã nguồn Java), sự xuất hiện của thư mục này trong plugins/ nhiều khả năng bắt nguồn từ việc sao chép nhầm đầu ra build hoặc giải nén nhầm artifact biên dịch từ một plugin tự phát triển khi triển khai lên server, thay vì một plugin runtime cung cấp API cho TuTienCore, MMOItems, MMOCore hay MythicMobs.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu dữ liệu kiểm tra nội dung bên trong trên snapshot cục bộ: Do tools/fetch_configs_and_facts.py loại trừ maven-status trong SKIP_PLUGIN_DIRS, không thể kiểm chứng trực tiếp các tệp con bên trong thư mục này trên server gốc từ bản snapshot hiện tại.
- Rác triển khai (deployment artifact clutter): Việc một thư mục mang tên maven-status tồn tại trong thư mục plugins/ của server đang chạy (cũng được ghi nhận tương tự trên server2_01e721c5) cho thấy quy trình deploy trước đây từng chép nhầm thư mục build Maven hoặc thư mục trung gian vào thư mục plugins/.
- Ảnh hưởng hiệu năng và bảo mật: Purpur chỉ nạp các tệp .jar hợp lệ trong plugins/, nên một thư mục không có JAR như maven-status không được nạp làm plugin và không tiêu tốn TPS. Không phát hiện mật khẩu, token bí mật hay thông tin nhạy cảm nào trong dữ liệu trích xuất hiện có.
- Khuyến nghị dọn dẹp: Khi dọn dẹp server hiện tại hoặc đóng gói môi trường mới sạch sẽ theo chuẩn OmniSMP, cần loại bỏ hoàn toàn thư mục maven-status khỏi plugins/ sau khi kiểm tra nhanh trên máy chủ gốc rằng không có script triển khai nào đang đọc tệp từ thư mục này.
