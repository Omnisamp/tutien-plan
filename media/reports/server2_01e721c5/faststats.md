# Kênh Báo Cáo Plugin: faststats (server2_01e721c5)

- **Mã kênh (Unit ID)**: `faststats`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Thư mục dữ liệu thống kê telemetry (không phải plugin gameplay độc lập)
- **Trạng thái**: Thư mục dữ liệu thống kê (plugin_dir_only, không có tệp JAR, bị loại trừ khỏi snapshot cục bộ)

## 1. Vai Trò & Tóm Tắt
faststats trên server2_01e721c5 không phải plugin gameplay mà chỉ là thư mục dữ liệu thống kê (telemetry/metrics), được phân loại là plugin_dir_only (không có tệp JAR) và bị loại trừ khỏi snapshot cục bộ.

## 2. Dùng Cho Việc Gì Trong Gameplay
Không có bất kỳ vai trò hay tính năng gameplay nào trong server TuTien Skyblock (SuperiorSkyblock2, TuTien, Turtle, Rozen). Người chơi không tương tác với faststats, không mở menu, không nhận vật phẩm, không mở rương, không chiến đấu với quái vật và không thực hiện giao dịch hay tiến trình tu luyện hoặc đảo Skyblock nào thông qua thành phần này. Mục đích của thư mục faststats (suy luận theo chuẩn thư viện FastStats) chỉ là lưu cấu hình và dữ liệu phục vụ gửi thống kê sử dụng (telemetry/metrics) cho các plugin khác.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Theo dữ liệu thực tế trong facts/server2_01e721c5/per_plugin/faststats.json và facts/server2_01e721c5_plugin_manifest.json, faststats được ghi nhận với kind là plugin_dir_only, jar_name là null, jar_descriptor là null, dir_report là null, special_summary rỗng và config_excerpts rỗng.
- Trong snapshots/server2_01e721c5/snapshot_index.json, faststats xuất hiện trong danh sách 167 thư mục của root.plugin_dirs_all trên máy chủ gốc, nhưng không có tệp .jar tương ứng trong danh sách 132 tệp JAR của root.plugin_jars_all.
- Trong tools/fetch_configs_and_facts.py, faststats nằm trong tập hợp loại trừ SKIP_PLUGIN_DIRS cùng với bStats, FancyAnalytics, maven-status, PluginMetrics và pStats. Vì vậy đường dẫn /root/omnisamp/is7mc_audit/snapshots/server2_01e721c5/plugins/faststats không được tải về snapshot cục bộ và không tồn tại trên đĩa tại thời điểm kiểm tra.
- Do không có tệp cấu hình nào được tải về trong snapshot cục bộ, không thể đọc trực tiếp các tùy chọn bên trong thư mục faststats (ví dụ trạng thái bật hoặc tắt gửi thống kê nếu có).

## 4. Lệnh & Quyền Chính
- Không có lệnh hay quyền nào được khai báo trong dữ liệu trích xuất của server2_01e721c5 vì jar_name là null và jar_descriptor là null.
- faststats trên server2_01e721c5 không có tệp JAR plugin độc lập nên không đăng ký lệnh cho người chơi hay quản trị viên trong game.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm (items): Không có vật phẩm nào trong dữ liệu trích xuất.
- Rương thưởng và tỷ lệ (crates, drop rates): Không có rương hay bảng tỷ lệ nào trong dữ liệu trích xuất.
- Giao diện menu (menus, GUI): Không có menu người chơi hay menu quản trị viên nào.
- Lệnh, thế giới, quái vật, cửa hàng (commands, worlds, mobs, shops): Không có lệnh, thế giới, quái vật hay cửa hàng nào được khai báo.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Không có tích hợp gameplay hay phụ thuộc plugin nào được khai báo trong jar_descriptor vì faststats không có tệp plugin.yml hay paper-plugin.yml riêng.
- Tìm kiếm trên toàn bộ snapshots/server2_01e721c5 và facts/server2_01e721c5 không ghi nhận cấu hình plugin nào khác tham chiếu trực tiếp tới faststats.
- Theo suy luận từ hệ sinh thái Bukkit, Paper và Purpur, thư mục plugins/faststats thường do thư viện thu thập chỉ số FastStats nhúng trong một hoặc nhiều plugin bên thứ ba tự động tạo ra khi khởi động máy chủ, chỉ phục vụ gửi thống kê vận hành chứ không cung cấp API gameplay cho SuperiorSkyblock2, TuTien, Turtle hay Rozen.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu tệp cấu hình trong bản snapshot cục bộ: Vì tools/fetch_configs_and_facts.py đưa faststats vào SKIP_PLUGIN_DIRS, thư mục /root/omnisamp/is7mc_audit/snapshots/server2_01e721c5/plugins/faststats không tồn tại cục bộ để kiểm chứng cấu hình thực tế. Nếu cần kiểm tra trạng thái bật/tắt gửi dữ liệu thống kê, cần đọc trực tiếp trên máy chủ gốc.
- Lưu lượng mạng nền và quyền riêng tư vận hành: Các thư viện thống kê dạng FastStats thường gửi thông số môi trường máy chủ (như phiên bản server, phiên bản plugin, số người chơi) ra dịch vụ bên ngoài theo định kỳ. Khi đóng gói hoặc vận hành máy chủ mới, quản trị viên nên kiểm tra tệp cấu hình opt-out trong plugins/faststats trên máy chủ thực tế nếu muốn tắt kết nối thống kê nền.
- Không cần di trú dữ liệu gameplay: Thành phần này không chứa dữ liệu vật phẩm, rương, quái vật, cửa hàng, đảo Skyblock hay tiến trình Tu Tiên, nên không cần chuyển đổi dữ liệu gameplay từ faststats khi tái cấu trúc server.
- Bảo mật: Không phát hiện mật khẩu, chuỗi kết nối JDBC hay token bí mật nào trong dữ liệu trích xuất hiện có của faststats.
