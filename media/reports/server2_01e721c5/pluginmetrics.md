# Kênh Báo Cáo Plugin: PluginMetrics (server2_01e721c5)

- **Mã kênh (Unit ID)**: `pluginmetrics`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Thư mục dữ liệu thống kê telemetry (plugin_dir_only, không có file JAR)
- **Trạng thái**: Thư mục dữ liệu thống kê (plugin_dir_only, không có JAR, bị loại trừ khỏi snapshot cục bộ)

## 1. Vai Trò & Tóm Tắt
PluginMetrics trên server2_01e721c5 không phải là một plugin tính năng gameplay mà chỉ là thư mục dữ liệu thống kê sử dụng (MCStats/PluginMetrics), tồn tại ở dạng plugin_dir_only (không có file JAR) và bị công cụ thu thập snapshot bỏ qua.

## 2. Dùng Cho Việc Gì Trong Gameplay
Không phục vụ bất kỳ chức năng gameplay nào trên server TuTien Skyblock (SuperiorSkyblock2, TuTien, Turtle, Rozen). Người chơi không tương tác với PluginMetrics, không mở menu, không nhận vật phẩm, không mở rương, không đánh quái và không giao dịch qua thành phần này. Thư mục này chỉ đóng vai trò lưu trữ cấu hình và định danh thống kê sử dụng (telemetry/metrics theo chuẩn MCStats cũ) cho các plugin trên server có nhúng thư viện này.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Trạng thái trích xuất thực tế trong facts/server2_01e721c5/per_plugin/pluginmetrics.json: kind là plugin_dir_only, jar_name là null, jar_descriptor là null, dir_report là null, sample_files rỗng, special_summary rỗng, config_excerpts rỗng.
- Trong snapshots/server2_01e721c5/snapshot_index.json, PluginMetrics xuất hiện trong danh sách thư mục plugin trên máy chủ gốc (cùng nhóm với bStats, faststats, maven-status, Updater, update), nhưng không có file .jar tương ứng trong plugin_jars_all.
- Trong tools/fetch_configs_and_facts.py, PluginMetrics nằm trong tập loại trừ SKIP_PLUGIN_DIRS cùng với bStats, FancyAnalytics, faststats, maven-status, pStats, update và Updater, do đó thư mục /root/omnisamp/is7mc_audit/snapshots/server2_01e721c5/plugins/PluginMetrics không được tải về bản snapshot cục bộ.
- Vì không có file cấu hình được trích xuất (như config.yml với tùy chọn opt-out hay guid thường có của PluginMetrics), không thể xác định từ dữ liệu cục bộ rằng server2_01e721c5 đang bật hay tắt gửi thống kê MCStats.

## 4. Lệnh & Quyền Chính
- Không có lệnh (commands) hay quyền (permissions) nào được ghi nhận trong dữ liệu trích xuất của server2_01e721c5 vì jar_name là null và jar_descriptor là null.
- PluginMetrics là thư mục dữ liệu của thư viện thống kê MCStats tích hợp bên trong các plugin khác, không phải plugin độc lập có plugin.yml hay paper-plugin.yml nên không đăng ký lệnh cho người chơi hoặc quản trị viên trong game.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm (items): Không có vật phẩm nào được khai báo trong dữ liệu.
- Rương và tỷ lệ (crates, drop rates): Không có rương hay bảng tỷ lệ nào trong dữ liệu.
- Menu và giao diện (menus, GUI): Không có menu người chơi hay menu quản trị viên nào trong dữ liệu.
- Lệnh, thế giới, quái, cửa hàng (commands, worlds, mobs, shops): Không có lệnh, thế giới, quái vật hay cửa hàng nào được khai báo.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Không có tích hợp gameplay hay phụ thuộc plugin nào được khai báo trong jar_descriptor.
- Trên server Purpur 1.21.11, thư mục plugins/PluginMetrics thường được tự động tạo khi một hoặc nhiều plugin đời cũ hoặc plugin có nhúng thư viện MCStats khởi chạy, hoạt động ở tầng thống kê nền và không cung cấp API gameplay cho SuperiorSkyblock2, TuTienCore, Turtle hay Rozen.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu dữ liệu cấu hình cục bộ: Do tools/fetch_configs_and_facts.py xếp PluginMetrics vào SKIP_PLUGIN_DIRS, thư mục /root/omnisamp/is7mc_audit/snapshots/server2_01e721c5/plugins/PluginMetrics không tồn tại trên máy phân tích. Nếu cần kiểm tra trạng thái opt-out thực tế, cần đọc trực tiếp trên máy chủ gốc.
- Rủi ro kết nối mạng nền và log rác: Thư viện MCStats cũ thường không còn ổn định hoặc ngừng phản hồi trên một số hệ thống, có thể gây cảnh báo hoặc timeout kết nối mạng định kỳ trong console nếu một plugin có nhúng MCStats trên server vẫn để opt-out: false. Cần kiểm tra và đặt opt-out: true trong plugins/PluginMetrics/config.yml trên server chạy thật nếu muốn chặn gửi thống kê cũ.
- Không ảnh hưởng tới việc chuyển đổi gameplay: Khi đóng gói hoặc chuẩn hóa server mới, không cần viết lại hay chuyển đổi PluginMetrics vì đây không phải thành phần gameplay của TuTien Skyblock.
- Bảo mật: Không phát hiện mật khẩu, token bí mật hay thông tin nhạy cảm nào trong phần dữ liệu trích xuất hiện có.
