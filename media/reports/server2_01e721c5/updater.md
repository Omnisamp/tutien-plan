# Kênh Báo Cáo Plugin: Updater (server2_01e721c5)

- **Mã kênh (Unit ID)**: `updater`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Hệ thống - Thư mục tồn dư / Không có JAR plugin độc lập (plugin_dir_only)
- **Trạng thái**: Thư mục tồn dư không có tệp JAR và không có tệp cấu hình (plugin_dir_only)

## 1. Vai Trò & Tóm Tắt
Updater trên server2_01e721c5 không phải là một plugin độc lập đang chạy mà chỉ là một mục thư mục đơn lẻ (plugin_dir_only) xuất hiện trong danh sách plugin_dirs_all của snapshot_index.json, không có tệp JAR và không có dữ liệu cấu hình nào được trích xuất.

## 2. Dùng Cho Việc Gì Trong Gameplay
Không có chức năng gameplay trực tiếp nào trên server2_01e721c5 (TuTien Skyblock Purpur 1.21.11). Đây chỉ là một thư mục tồn dư trên server gốc (thường do thư viện tự động kiểm tra cập nhật của một plugin cũ hoặc plugin đã gỡ bỏ trước đó tạo ra), không có plugin JAR hoạt động và không tác động đến cơ chế Skyblock, Tu Tiên, Turtle hay Rozen của người chơi.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Trạng thái snapshot: kind là plugin_dir_only, chỉ ghi nhận tên thư mục Updater trong danh sách root.plugin_dirs_all của snapshot_index.json trên server2_01e721c5.
- Không có tệp JAR: jar_name là null và không có tệp JAR nào chứa từ khóa upd trong danh sách root.plugin_jars_all hoặc jar_descriptors của server2_01e721c5.
- Không có dữ liệu cấu hình: dir_report là null, special_summary rỗng, config_excerpts rỗng, sample_files rỗng và thư mục snapshots/server2_01e721c5/plugins/Updater không tồn tại ở bản tải về local.
- Phân biệt với thư mục cập nhật của Purpur/Bukkit: file bukkit.yml của server2_01e721c5 khai báo settings.update-folder là update (thư mục update cũng có mặt trong root.plugin_dirs_all), không phải Updater.

## 4. Lệnh & Quyền Chính
- Không ghi nhận lệnh hay quyền hạn nào do jar_name và jar_descriptor đều bằng null, không có tệp plugin.yml hoặc paper-plugin.yml được trích xuất trên server2_01e721c5.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm tùy chỉnh, rương phần thưởng (crate), tỷ lệ rơi đồ, menu GUI, thế giới, quái vật hay cửa hàng (shop) nào được khai báo trong dữ liệu của Updater trên server2_01e721c5.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Không ghi nhận liên kết hay tích hợp trực tiếp nào từ Updater đến SuperiorSkyblock2, TuTien, Turtle hay Rozen vì không có mã nguồn JAR và không có tệp cấu hình.
- Một số plugin khác trên server2_01e721c5 có tùy chọn tự động cập nhật trong cấu hình riêng như ProtocolLib (plugins/ProtocolLib/config.yml bật notify: true, download: false, delay: 43200), LagFixer (plugins/LagFixer/config.yml tắt updater: false) và Nexo (plugins/Nexo/settings.yml tắt các cờ ItemUpdater: false), nhưng không có bằng chứng cho thấy chúng đọc hay ghi vào plugins/Updater.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Không ảnh hưởng hiệu năng: do không có tệp JAR hay mã nguồn thực thi, Updater không tiêu tốn CPU, RAM hay gây ảnh hưởng đến TPS của server Purpur 1.21.11.
- Thiếu dữ liệu kiểm tra sâu: dir_report bằng null và thư mục plugins/Updater không có mặt trong snapshot local, nhiều khả năng thư mục trên server gốc bị rỗng hoặc không chứa tệp cấu hình dạng YAML, JSON, TOML được bộ thu thập tải về.
- Rủi ro rác thư mục và nhầm lẫn khi bảo trì: thư mục plugins/Updater thường là dấu vết của thư viện Gravity Updater hoặc một plugin Updater cũ đã bị xóa nhưng chưa xóa thư mục dữ liệu. Nên kiểm tra trực tiếp trên server gốc xem bên trong plugins/Updater có tệp ẩn hay JAR sót lại không, nếu rỗng thì có thể dọn dẹp để tránh nhầm lẫn với thư mục update của bukkit.yml.
