# Kênh Báo Cáo Plugin: faststats (server1_7943d656)

- **Mã kênh (Unit ID)**: `faststats`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Thư mục dữ liệu thống kê telemetry (không phải plugin gameplay độc lập)
- **Trạng thái**: Thư mục dữ liệu thống kê (plugin_dir_only, không có tệp JAR, bị loại trừ khỏi snapshot cục bộ)

## 1. Vai Trò & Tóm Tắt
faststats trên server1_7943d656 không phải là plugin gameplay mà chỉ là thư mục dữ liệu thống kê sử dụng (metrics/telemetry), tồn tại ở dạng plugin_dir_only (không có tệp JAR) và bị công cụ thu thập snapshot bỏ qua.

## 2. Dùng Cho Việc Gì Trong Gameplay
Không có bất kỳ vai trò hay tính năng gameplay nào trong server Tu Tiên / MMORPG. Người chơi không tương tác với faststats, không mở menu, không nhận vật phẩm, không mở rương, không chiến đấu với quái vật và không thực hiện giao dịch hay tiến trình tu luyện nào qua thành phần này. Mục đích duy nhất của thư mục faststats là lưu trữ dữ liệu và cấu hình phục vụ việc gửi thống kê sử dụng (telemetry/metrics) cho thư viện FastStats nhúng trong các plugin khác.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Theo dữ liệu thực tế trong facts/server1_7943d656/per_plugin/faststats.json và facts/server1_7943d656_plugin_manifest.json, faststats được ghi nhận với trạng thái kind là plugin_dir_only, jar_name là null, jar_descriptor là null, dir_report là null, sample_files rỗng, special_summary rỗng và config_excerpts rỗng.
- Trong snapshots/server1_7943d656/snapshot_index.json, faststats xuất hiện trong danh sách plugin_dirs_all trên máy chủ gốc, nhưng không có tệp .jar tương ứng trong danh sách 86 tệp JAR của plugin_jars_all.
- Trong tools/fetch_configs_and_facts.py, thư mục faststats nằm trong danh sách loại trừ SKIP_PLUGIN_DIRS cùng với bStats, FancyAnalytics, maven-status, PluginMetrics và pStats. Vì vậy thư mục /root/omnisamp/is7mc_audit/snapshots/server1_7943d656/plugins/faststats không được tải về snapshot cục bộ và không tồn tại trên đĩa tại thời điểm kiểm tra.
- Do không có tệp cấu hình nào được trích xuất trong snapshot cục bộ, không thể đọc trực tiếp giá trị cấu hình bên trong thư mục này (chẳng hạn trạng thái bật hay tắt gửi dữ liệu thống kê nếu có).

## 4. Lệnh & Quyền Chính
- Không có lệnh hay quyền nào được khai báo trong dữ liệu trích xuất của server1_7943d656 vì jar_name là null và jar_descriptor là null.
- faststats trên server này không tồn tại dưới dạng tệp JAR plugin độc lập nên không đăng ký lệnh cho người chơi hay quản trị viên trong game.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm (items): Không có vật phẩm nào trong dữ liệu trích xuất.
- Rương thưởng và tỷ lệ (crates, drop rates): Không có rương hay bảng tỷ lệ nào trong dữ liệu trích xuất.
- Giao diện menu (menus, GUI): Không có menu người chơi hay menu quản trị viên nào.
- Lệnh, thế giới, quái vật, cửa hàng (commands, worlds, mobs, shops): Không có lệnh, thế giới, quái vật hay cửa hàng nào được khai báo.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Không có tích hợp gameplay hay phụ thuộc plugin nào được khai báo trong jar_descriptor vì faststats không có plugin.yml hay paper-plugin.yml riêng.
- Trong hệ sinh thái Bukkit, Paper và Purpur, thư mục plugins/faststats thường do thư viện thống kê FastStats được nhúng sẵn trong một hoặc nhiều plugin bên thứ ba tự động tạo ra khi máy chủ khởi động. Thành phần này chỉ hoạt động ở tầng thu thập chỉ số vận hành và không cung cấp API hay tính năng gameplay cho TuTienCore hoặc các plugin Tu Tiên khác.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu tệp cấu hình trong bản sao lưu cục bộ: Vì tools/fetch_configs_and_facts.py đưa faststats vào SKIP_PLUGIN_DIRS, đường dẫn /root/omnisamp/is7mc_audit/snapshots/server1_7943d656/plugins/faststats không có dữ liệu cục bộ để kiểm chứng tùy chọn bật hoặc tắt thu thập thống kê. Nếu muốn kiểm tra cấu hình thực tế như trạng thái opt-out hay server UUID, cần đọc trực tiếp trên máy chủ gốc.
- Lưu lượng mạng nền và quyền riêng tư vận hành: Các thư viện thống kê như FastStats gửi dữ liệu môi trường máy chủ (phiên bản server, phiên bản plugin, số người chơi) ra dịch vụ bên ngoài theo định kỳ. Nếu muốn máy chủ vận hành sạch và không phát sinh kết nối thống kê ngoài ý muốn, quản trị viên cần kiểm tra cấu hình opt-out trong thư mục plugins/faststats trên máy chủ thực tế.
- Không ảnh hưởng tới tái cấu trúc gameplay: Thành phần này không chứa dữ liệu vật phẩm, quái, cửa hàng, rương hay tiến trình Tu Tiên, nên khi di trú hoặc đóng gói server mới không cần chuyển đổi dữ liệu gameplay từ faststats.
- Bảo mật: Không phát hiện mật khẩu, chuỗi kết nối JDBC hay token bí mật nào trong dữ liệu trích xuất hiện có của faststats.
