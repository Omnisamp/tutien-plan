# Kênh Báo Cáo Plugin: PluginMetrics (server1_7943d656)

- **Mã kênh (Unit ID)**: `pluginmetrics`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Thư mục dữ liệu thống kê telemetry (không phải plugin gameplay độc lập)
- **Trạng thái**: Thư mục dữ liệu thống kê (plugin_dir_only, không có JAR, bị loại trừ khỏi snapshot cục bộ)

## 1. Vai Trò & Tóm Tắt
PluginMetrics trên server1_7943d656 không phải là một plugin tính năng mà chỉ là thư mục dữ liệu thống kê sử dụng (metrics/telemetry theo chuẩn MCStats cũ), tồn tại ở dạng plugin_dir_only (không có tệp JAR) và bị công cụ thu thập snapshot bỏ qua.

## 2. Dùng Cho Việc Gì Trong Gameplay
Không có bất kỳ chức năng gameplay nào cho server Tu Tiên / MMORPG. Người chơi không tương tác với PluginMetrics, không mở menu, không nhận vật phẩm, không mở rương, không đánh quái và không thực hiện giao dịch nào qua thành phần này. Vai trò duy nhất của thư mục này là lưu cấu hình và định danh thống kê sử dụng (metrics/telemetry) cho thư viện MCStats gắn kèm trong các plugin khác.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Theo dữ liệu thực tế trong facts/server1_7943d656/per_plugin/pluginmetrics.json và facts/server1_7943d656_plugin_manifest.json, PluginMetrics có trạng thái kind: plugin_dir_only, jar_name: null, jar_descriptor: null, dir_report: null, sample_files: [], special_summary: {}, config_excerpts: {}.
- Trong snapshots/server1_7943d656/snapshot_index.json, PluginMetrics được liệt kê trong danh sách thư mục plugin trên server nguồn, nhưng không có tệp .jar tương ứng.
- Trong tools/fetch_configs_and_facts.py, PluginMetrics nằm trong danh sách loại trừ SKIP_PLUGIN_DIRS cùng với bStats, FancyAnalytics, faststats, maven-status và pStats. Vì vậy thư mục /root/omnisamp/is7mc_audit/snapshots/server1_7943d656/plugins/PluginMetrics không được tải về snapshot cục bộ và không tồn tại trong thư mục snapshot này.
- Không có tệp cấu hình chi tiết nào của PluginMetrics được trích xuất trong snapshot hiện tại, nên không thể đọc trực tiếp trạng thái bật hoặc tắt thu thập thống kê (như tùy chọn opt-out hay debug thường có ở thư mục PluginMetrics) từ bản sao lưu cục bộ.

## 4. Lệnh & Quyền Chính
- Không có lệnh (commands) hay quyền (permissions) nào được ghi nhận trong dữ liệu trích xuất của server1_7943d656 (jar_name: null, jar_descriptor: null).
- PluginMetrics là thư mục dữ liệu do thư viện thống kê MCStats tích hợp sẵn trong các plugin Bukkit, Spigot, Paper hoặc Purpur tạo ra, không phải plugin có tệp JAR độc lập nên không đăng ký lệnh cho người chơi hay quản trị viên trong game.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm (items): Không có vật phẩm nào trong dữ liệu cấu hình.
- Rương thưởng và tỷ lệ (crates, drop rates): Không có rương hay bảng tỷ lệ nào.
- Giao diện menu (menus, GUI): Không có menu hay giao diện người chơi, quản trị viên nào.
- Lệnh, thế giới, quái, cửa hàng (commands, worlds, mobs, shops): Không có lệnh, thế giới, quái vật hay cửa hàng nào được khai báo.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Không có tích hợp gameplay hay phụ thuộc plugin nào được khai báo vì PluginMetrics không có jar_descriptor (plugin.yml hoặc paper-plugin.yml).
- Trong hệ sinh thái Purpur hoặc Paper, thư mục plugins/PluginMetrics thường được tự động tạo ra khi một hoặc nhiều plugin cũ có nhúng thư viện MCStats khởi chạy trên server, hoạt động độc lập ở tầng thư viện thống kê và không cung cấp API gameplay cho TuTienCore hay các plugin Tu Tiên khác.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu dữ liệu cấu hình cục bộ: Vì tools/fetch_configs_and_facts.py xếp PluginMetrics vào SKIP_PLUGIN_DIRS, thư mục /root/omnisamp/is7mc_audit/snapshots/server1_7943d656/plugins/PluginMetrics không tồn tại trên máy phân tích. Nếu cần kiểm tra giá trị thực tế bên trong (như trạng thái opt-out), cần truy cập trực tiếp máy chủ gốc.
- Lưu lượng mạng nền và lỗi kết nối: Thư viện MCStats cũ (mcstats.org) từng ngừng hoạt động hoặc phản hồi chậm trong nhiều giai đoạn, có thể gây log cảnh báo kết nối mạng định kỳ nếu một plugin cũ trên server đang bật gửi metrics mà không đặt opt-out: true.
- Không ảnh hưởng gameplay và không cần tái cấu trúc: Khi chuẩn hóa hoặc đóng gói server mới (như OmniSMP), không cần chuyển đổi hay viết lại PluginMetrics; chỉ cần bỏ qua thư mục này hoặc kiểm tra đặt opt-out: true trên server đang chạy nếu muốn chặn kết nối thống kê ra ngoài.
- Bảo mật: Không phát hiện mật khẩu, token bí mật hay dữ liệu nhạy cảm nào trong phần dữ liệu trích xuất hiện có.
