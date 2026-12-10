# Kênh Báo Cáo Plugin: update (server2_01e721c5)

- **Mã kênh (Unit ID)**: `update`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Thư mục hệ thống Bukkit/Purpur (không phải plugin gameplay)
- **Trạng thái**: Không phải plugin thực thi (chỉ là thư mục hệ thống rỗng trong snapshot, không có JAR và không có file cấu hình)

## 1. Vai Trò & Tóm Tắt
Thư mục `plugins/update` trên `server2_01e721c5` (Purpur 1.21.11) không phải là một plugin độc lập mà là thư mục staging cập nhật plugin mặc định của Bukkit/Paper/Purpur, được khai báo tại `bukkit.yml` với giá trị `settings.update-folder: update`.

## 2. Dùng Cho Việc Gì Trong Gameplay
Không có tác động trực tiếp đến gameplay hay nội dung chơi của TuTien Skyblock. Đây chỉ là thư mục chờ (staging directory) của hệ thống Purpur/Bukkit dùng để quản trị viên hoặc cơ chế auto-update đặt bản cập nhật `.jar` của các plugin trước khi khởi động lại server.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Trong dữ liệu trích xuất (`kind: plugin_dir_only`, `jar_name: null`, `dir_report: null`, `sample_files: []`, `config_excerpts: {}`), thư mục `plugins/update` không chứa file cấu hình hay JAR nào được tải về trong snapshot.
- Trong `bukkit.yml`, thiết lập `settings.update-folder: update` kích hoạt cơ chế staging cập nhật plugin mặc định của Bukkit, Paper và Purpur: khi quản trị viên hoặc tính năng tự động cập nhật đặt file `.jar` mới vào `plugins/update`, Purpur sẽ tự động thay thế file `.jar` tương ứng trong `plugins/` ở lần khởi động lại kế tiếp.
- Trong `snapshot_index.json`, mục `update` chỉ xuất hiện trong danh sách `root.plugin_dirs_all`, không nằm trong `jar_descriptors` hay `dir_reports`, và thư mục `plugins/update` không tồn tại trên bản snapshot cục bộ.

## 4. Lệnh & Quyền Chính
- Không có lệnh (commands) hay quyền hạn (permissions) riêng vì `update` không có file .jar và không có plugin.yml hoặc paper-plugin.yml.
- Cấu hình liên quan nằm trong file `bukkit.yml` của server tại khóa `settings.update-folder: update`.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương (crates), tỷ lệ rơi/trao thưởng, menu GUI, cửa hàng (shop), quái vật, hay thế giới riêng nào vì `update` là thư mục hệ thống và không có dữ liệu cấu hình nào bên trong (`sample_files: []`, `config_excerpts: {}`).

## 6. Liên Kết Hệ Sinh Thái Plugin
- Hỗ trợ chung cho mọi plugin trên server Purpur 1.21.11 thông qua cơ chế `update-folder: update` của `bukkit.yml` khi thay thế file JAR lúc khởi động lại.
- Lưu ý phân biệt với thư mục `Updater` (một mục khác cũng xuất hiện trong `root.plugin_dirs_all` của `snapshot_index.json`) và các plugin bên thứ ba khác có cơ chế tải bản cập nhật tự động vào `plugins/update`.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Bản chất kỹ thuật: `kind` là `plugin_dir_only`, `jar_name` và `jar_descriptor` đều là `null`, xác nhận `update` không có mã thực thi plugin. Không cần tính toán như một plugin tính năng khi quy hoạch hoặc di trú cấu hình.
- Rủi ro vận hành khi cập nhật: nếu một plugin nào đó hoặc nhân sự vận hành để quên file `.jar` cũ, file `.jar` lỗi phiên bản, hoặc file trùng tên nhưng khác phiên bản API bên trong `plugins/update` trên server thật, Purpur sẽ tự động ghi đè plugin tương ứng trong `plugins/` ở lần khởi động lại tiếp theo. Cần kiểm tra thư mục `plugins/update` trên server gốc trước mỗi đợt bảo trì restart.
- Kiểm soát nguồn cập nhật: nếu trên server đang có các plugin có tính năng auto-update hoặc các bản sao lưu nhập nhằng (trong `snapshot_index.json` ghi nhận cùng lúc nhiều thư mục backup và cả thư mục `Updater`), cần tắt auto-download không kiểm duyệt để tránh ghi đè phiên bản ngoài ý muốn vào `plugins/update`.
