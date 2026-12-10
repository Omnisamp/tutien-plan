# Kênh Báo Cáo Plugin: backup (server1_7943d656)

- **Mã kênh (Unit ID)**: `backup`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Thư mục sao lưu vận hành (không phải plugin gameplay)
- **Trạng thái**: Thư mục rác hoặc sao lưu vận hành (plugin_dir_only, không có JAR thực thi)

## 1. Vai Trò & Tóm Tắt
Thư mục plugins/backup trên server1_7943d656 không phải là một plugin hoạt động mà là thư mục phụ dùng cho việc lưu trữ bản sao lưu file JAR cũ trong quá trình vận hành và cập nhật server. Dữ liệu trích xuất cho thấy không có file JAR, không có file mô tả plugin.yml và không có cấu hình gameplay nào được nạp.

## 2. Dùng Cho Việc Gì Trong Gameplay
Không có vai trò trực tiếp trong gameplay Tu Tiên hay MMORPG. Đây chỉ là thư mục lưu trữ (archive/backup) nằm bên trong thư mục plugins/ để phục vụ công tác vận hành, sao lưu file JAR cũ khi triển khai bản cập nhật, không phải một plugin chạy trên server cho người chơi tương tác.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Trong snapshot_index.json của server1_7943d656, backup chỉ xuất hiện trong danh sách thư mục plugin_dirs_all (dòng 137) với loại plugin_dir_only.
- Không có jar_name, jar_descriptor, dir_report, sample_files, special_summary hay config_excerpts nào thuộc về plugin backup.
- Công cụ thu thập dữ liệu fetch_configs_and_facts.py đã bỏ qua thư mục plugins/backup (xếp vào nhóm SKIP_PLUGIN_DIRS và SKIP_SUBDIR_NAMES cùng với .paper-remapped, bStats, faststats, PluginMetrics, Updater, update) nên không tải file nào về thư mục snapshot cục bộ.
- Trong mã nguồn bổ trợ (repos/TuTienCore/scripts/deploy_jar_to_is7mc.py và sftp_deploy_is7mc.py), đường dẫn plugins/backup được dùng làm thư mục lưu trữ bản sao lưu file JAR cũ (ví dụ TuTienCore-backup-<timestamp>.jar) trước khi ghi đè file JAR mới lên server.

## 4. Lệnh & Quyền Chính
- Không có lệnh (command) hay quyền hạn (permission) nào vì không có file JAR hoặc plugin.yml/paper-plugin.yml đi kèm.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương, tỷ lệ rơi, menu GUI, lệnh, thế giới, quái vật hay cửa hàng nào trong dữ liệu thực tế vì đây không phải plugin gameplay.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Được các script triển khai của TuTienCore sử dụng để cất giữ bản sao lưu file JAR cũ khi cập nhật plugin qua SFTP.
- Không có tích hợp gameplay hay API với các plugin khác trên Purpur 1.21.11.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Không phát hiện rủi ro xung đột TPS hoặc lỗi khởi động plugin trực tiếp vì Purpur chỉ nạp file .jar nằm ở thư mục gốc plugins/, không nạp plugin từ thư mục con plugins/backup.
- Để thư mục backup bên trong plugins/ gây nhầm lẫn cho công cụ quét tự động và người kiểm toán (khiến snapshot_index.json ghi nhận backup trong plugin_dirs_all như một thư mục plugin). Server đã có sẵn thư mục backups/ và _backups/ ở thư mục gốc (root_dirs), nên đưa dữ liệu sao lưu ra khỏi plugins/ để tránh lẫn lộn giữa dữ liệu cấu hình plugin đang chạy và file lưu trữ vận hành.
- Cần rà soát trên server thật xem bên trong plugins/backup có còn lưu các bản JAR cũ hoặc file cấu hình nhạy cảm nào không, đồng thời dọn dẹp hoặc di chuyển sang thư mục backups/ ở cấp gốc nếu cần thiết.
