# Kênh Báo Cáo Plugin: FancyAnalytics (server1_7943d656)

- **Mã kênh (Unit ID)**: `fancyanalytics`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Thư mục dữ liệu telemetry và báo lỗi nội bộ (không phải plugin gameplay độc lập)
- **Trạng thái**: Thư mục dữ liệu telemetry (plugin_dir_only, không có file JAR độc lập, bị bỏ qua khi đóng gói snapshot vì thuộc nhóm metrics)

## 1. Vai Trò & Tóm Tắt
FancyAnalytics trên server1_7943d656 không phải là một plugin độc lập mà chỉ là thư mục dữ liệu telemetry và báo lỗi (tương tự bStats hoặc PluginMetrics) được tạo ra bởi các plugin thuộc hệ sinh thái FancyPlugins đang chạy trên server.

## 2. Dùng Cho Việc Gì Trong Gameplay
Không có chức năng gameplay nào cho người chơi Tu Tiên / MMORPG. Người chơi không tương tác trực tiếp với FancyAnalytics, không nhận vật phẩm, không mở menu, không đánh quái hay giao dịch qua thành phần này. Vai trò duy nhất là lưu cấu hình thu thập thống kê hoạt động và gửi báo cáo lỗi tự động về máy chủ phát triển của bộ plugin FancyPlugins (như FancyHolograms và FancyNpcs).

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Trong facts/server1_7943d656/per_plugin/fancyanalytics.json, trạng thái được ghi nhận là kind: plugin_dir_only, jar_name: null, jar_descriptor: null, dir_report: null, sample_files: [], special_summary: {}, config_excerpts: {}.
- Trong snapshot_index.json của server1_7943d656, FancyAnalytics xuất hiện trong danh sách plugin_dirs_all nhưng không có file .jar tương ứng nào trong thư mục plugins/.
- Trong công cụ thu thập tools/fetch_configs_and_facts.py, thư mục FancyAnalytics nằm trong danh sách loại trừ SKIP_PLUGIN_DIRS cùng với bStats, faststats, maven-status, PluginMetrics và pStats nên snapshot server1_7943d656 không tải về các file bên trong thư mục này.
- Tham chiếu lịch sử cấu hình trong dossier-2026-11-07/evidence/server-config/plugins/FancyAnalytics/config.json cho thấy thư mục này chỉ chứa cấu hình gửi telemetry và báo cáo lỗi (send_metrics: true, send_errors: true, disable_logging: false, kèm sender_id đã được ẩn). Không có cấu hình gameplay nào trong dữ liệu này.

## 4. Lệnh & Quyền Chính
- Không có lệnh và permission nào trong dữ liệu trích xuất của server1_7943d656 (jar_name: null, jar_descriptor: null).
- FancyAnalytics chỉ là thư mục dữ liệu do các plugin hệ FancyInnovations tạo ra, không đăng ký lệnh cho người chơi hay quản trị viên trong game.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm (items) nào được khai báo.
- Không có rương thưởng (crates) hay tỷ lệ rơi (drop rates) nào.
- Không có menu hay giao diện GUI nào.
- Không có thế giới (worlds), quái vật (mobs) hay cửa hàng (shops) nào.

## 6. Liên Kết Hệ Sinh Thái Plugin
- FancyHolograms (FancyHolograms-2.12.0.jar): plugin hiển thị hologram có mặt trên server1_7943d656, thuộc cùng hệ sinh thái FancyPlugins sử dụng thư mục FancyAnalytics để lưu thông tin telemetry và gửi báo cáo lỗi.
- FancyNpcs (FancyNpcs-2.12.0.jar): plugin quản lý NPC có mặt trên server1_7943d656, thuộc cùng hệ sinh thái FancyPlugins sử dụng thư mục FancyAnalytics cho mục đích thu thập số liệu vận hành và lỗi kỹ thuật.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thư mục này bị bỏ qua trong fetch_configs_and_facts.py (SKIP_PLUGIN_DIRS), do đó nếu cần kiểm tra kỹ trạng thái bật hoặc tắt send_metrics và send_errors hiện tại trên server1_7943d656 thì cần đọc trực tiếp file config.json trên server nguồn vì snapshot không lưu nội dung bên trong.
- Trong dữ liệu tham chiếu trước đó (dossier-2026-11-07), send_metrics và send_errors đều đang đặt ở mức true: điều này gây phát sinh kết nối mạng ra ngoài để gửi thống kê sử dụng và stacktrace lỗi tự động khi FancyHolograms hoặc FancyNpcs hoạt động.
- Rủi ro bảo mật và hiệu năng thấp: thư mục không chứa dữ liệu gameplay hay vật phẩm, nhưng việc gửi báo cáo lỗi tự động có thể gửi kèm một số thông tin môi trường server nếu có lỗi xảy ra; có thể cân nhắc tắt send_metrics và send_errors nếu server yêu cầu hạn chế kết nối outbound.
- Trong quá trình audit và tái cấu trúc sang OmniSMP, không cần viết lại hay thay thế FancyAnalytics như một plugin tính năng; chỉ cần loại bỏ thư mục telemetry này hoặc tắt telemetry khi thay thế hoặc đóng gói bộ plugin hiển thị hologram và NPC.
