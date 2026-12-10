# Kênh Báo Cáo Plugin: FancyAnalytics (server2_01e721c5)

- **Mã kênh (Unit ID)**: `fancyanalytics`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Telemetry và Dữ liệu Hệ thống (Thư mục dữ liệu plugin, không có file JAR độc lập)
- **Trạng thái**: Chỉ là thư mục dữ liệu telemetry (plugin_dir_only), không có file JAR và không có file cấu hình được tải trong snapshot

## 1. Vai Trò & Tóm Tắt
FancyAnalytics trên server2_01e721c5 không phải là một plugin độc lập mà chỉ là thư mục dữ liệu telemetry và báo cáo lỗi (tương tự bStats hoặc PluginMetrics) được tạo bởi các plugin thuộc hệ Fancy đang chạy trên server.

## 2. Dùng Cho Việc Gì Trong Gameplay
FancyAnalytics không có bất kỳ tính năng gameplay nào trong server TuTien Skyblock (Purpur 1.21.11). Người chơi không tương tác trực tiếp với FancyAnalytics, không mở menu, không nhận vật phẩm hay thưởng, không đánh quái và không giao dịch qua thành phần này. Đây chỉ là thư mục dữ liệu phục vụ thu thập telemetry (số liệu sử dụng và báo cáo lỗi kỹ thuật) do các plugin thuộc bộ Fancy (FancyHolograms và FancyNpcs) tạo ra. Mọi chức năng hiển thị cho người chơi đều nằm ở FancyHolograms và FancyNpcs chứ không nằm ở FancyAnalytics.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Trạng thái trong facts/server2_01e721c5/per_plugin/fancyanalytics.json: kind là plugin_dir_only, jar_name là null, jar_descriptor là null, dir_report là null, special_summary rỗng, config_excerpts rỗng.
- Trong snapshots/server2_01e721c5/snapshot_index.json, FancyAnalytics chỉ xuất hiện trong danh sách thư mục plugin_dirs_all (cùng nhóm thư mục thống kê với bStats và PluginMetrics) và không có file .jar trong plugin_jars_all.
- Thư mục cục bộ /root/omnisamp/is7mc_audit/snapshots/server2_01e721c5/plugins/FancyAnalytics không tồn tại trên đĩa vì trong tools/fetch_configs_and_facts.py (dòng 40), FancyAnalytics nằm trong tập loại trừ SKIP_PLUGIN_DIRS cùng với bStats, faststats, maven-status, PluginMetrics và pStats.
- Do bị loại trừ khỏi quá trình tải cấu hình SFTP, snapshot hiện tại không chứa tệp cấu hình nội bộ (ví dụ file cấu hình telemetry) của thư mục FancyAnalytics trên server2_01e721c5.

## 4. Lệnh & Quyền Chính
- Không ghi nhận bất kỳ lệnh (commands) hay quyền hạn (permissions) nào thuộc FancyAnalytics vì plugin này không có file .jar (jar_name: null, jar_descriptor: null).
- Các lệnh quản trị và tương tác thực tế nằm ở hai plugin gốc trong cùng hệ Fancy là FancyHolograms (FancyHolograms-2.10.0.188.jar) và FancyNpcs (FancyNpcs-2.10.0.361.jar).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương (crates), tỷ lệ rơi, menu, lệnh người chơi, thế giới, quái vật hay shop nào được cấu hình trong FancyAnalytics (config_excerpts: {}).
- Trong hệ thống liên quan trực tiếp là FancyHolograms và FancyNpcs trên server2_01e721c5, các thành phần hiển thị gameplay được quan sát gồm: hologram TOP_DaoTien và TOP_TuVi tại thế giới spawn (FancyHolograms), cùng các NPC tại thế giới spawn như Spawn_AH, Spawn_Menu (gán hành động player_command: menu), Spawn_Team và Spawn_Quest (FancyNpcs). FancyAnalytics không lưu giữ các cấu hình này.

## 6. Liên Kết Hệ Sinh Thái Plugin
- FancyHolograms (FancyHolograms-2.10.0.188.jar, kích thước 1220730 bytes): plugin hiển thị hologram đang hoạt động trên server2_01e721c5, là nguồn tạo ra thư mục dữ liệu FancyAnalytics để lưu cấu hình thu thập số liệu vận hành và báo lỗi.
- FancyNpcs (FancyNpcs-2.10.0.361.jar, kích thước 6665398 bytes): plugin NPC cùng hệ sinh thái Fancy đang hoạt động trên server2_01e721c5, dùng chung cơ chế telemetry của thư mục FancyAnalytics.
- Cơ chế snapshot trong tools/fetch_configs_and_facts.py: xếp FancyAnalytics vào nhóm thư mục thống kê bị bỏ qua khi đồng bộ SFTP, tương đương bStats và PluginMetrics.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Không có giá trị nghiệp vụ hay logic Tu Tiên Skyblock nào cần port hoặc viết lại từ FancyAnalytics khi tái cấu trúc server.
- Rủi ro thiếu dữ liệu kiểm chứng cấu hình: vì FancyAnalytics nằm trong SKIP_PLUGIN_DIRS của tools/fetch_configs_and_facts.py nên không tải được nội dung thư mục từ server2_01e721c5; không thể xác minh trực tiếp trạng thái bật hay tắt gửi telemetry/báo lỗi trong thư mục này trên server gốc.
- Rủi ro kết nối ngoài và quyền riêng tư vận hành: thành phần FancyAnalytics thuộc bộ FancyHolograms và FancyNpcs gửi số liệu thống kê và báo lỗi ra máy chủ bên ngoài. Khi đóng gói hoặc vận hành môi trường mới, cần kiểm tra và tắt telemetry nếu cần kiểm soát lưu lượng outbound hoặc loại bỏ thư mục dư thừa nếu thay thế hai plugin Fancy.
- Lưu ý bổ sung từ snapshot_index.json: cả hai file JAR liên quan (FancyHolograms-2.10.0.188.jar và FancyNpcs-2.10.0.361.jar) đều gặp lỗi đọc descriptor ("unpack requires a buffer of 32 bytes") trong lúc quét tự động, dù các tệp .yml cấu hình của chúng vẫn được tải đầy đủ.
