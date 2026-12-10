# Kênh Báo Cáo Plugin: RoseGarden (server2_01e721c5)

- **Mã kênh (Unit ID)**: `rosegarden`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Thư viện lõi hệ thống (Core Library / Shared Data Directory) - Không phải plugin độc lập
- **Trạng thái**: Hoạt động bình thường ở mức thư mục nền tảng, nhưng có dấu hiệu tích tụ rác tệp thư viện native (.so và .lck) cần dọn dẹp và kiểm tra cơ chế giải phóng khi khởi động lại.

## 1. Vai Trò & Tóm Tắt
RoseGarden trên server server2_01e721c5 là thư mục dữ liệu chia sẻ của thư viện lõi Rosewood Development (không có file JAR riêng, kind: plugin_dir_only), phục vụ nền tảng cho plugin cùng nhà phát triển có mặt trên server là PlayerPoints-3.3.3.jar. Thư mục này chỉ có 2 tệp cấu hình YAML đơn giản để bật kiểm tra cập nhật và cấu hình lệnh /rwd, nhưng đang tồn đọng 240 tệp nhị phân (.so và .lck) với tổng dung lượng gần 129 MB.

## 2. Dùng Cho Việc Gì Trong Gameplay
RoseGarden là thư viện lõi (core library) của Rosewood Development, không tạo ra nội dung gameplay trực tiếp cho người chơi như vật phẩm, rương, quái vật, thế giới, shop hay menu. Trong hệ thống TuTien Skyblock của server2_01e721c5, vai trò gián tiếp của thư mục này là cung cấp khung lệnh, kiểm tra cập nhật và tài nguyên chạy nền cho plugin kinh tế điểm PlayerPoints (loại tiền tệ điểm tích lũy/nạp bên cạnh Vault).

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Kiểm tra cập nhật tập trung (plugins/RoseGarden/config.yml): đặt check-updates: true, tự động kiểm tra phiên bản mới cho các plugin chạy trên nền RoseGarden và gửi thông báo cho người chơi có quyền rosegarden.updates.
- Quản lý lệnh /rwd (plugins/RoseGarden/commands/rwd.yml): cho phép bật hoặc tắt lệnh (enabled: true), đổi tên lệnh chính (name: rwd), thêm bí danh (aliases: []), và đặt độ ưu tiên ghi đè lệnh của plugin khác (priority: false). Thay đổi name hoặc aliases yêu cầu khởi động lại server để áp dụng đầy đủ.
- Lưu trữ tệp thư viện native (.so) và tệp khóa (.lck): thư mục plugins/RoseGarden đang chứa 120 tệp .so và 120 tệp .lck (chiếm phần lớn trong tổng số 242 tệp và 128972627 byte dữ liệu), bỏ qua khi tải snapshot vì là tệp nhị phân không phải văn bản.

## 4. Lệnh & Quyền Chính
- Lệnh /rwd (cấu hình trong plugins/RoseGarden/commands/rwd.yml): enabled: true, aliases: [], priority: false. Đây là lệnh quản trị chung của thư viện RoseGarden (Rosewood Development).
- Quyền rosegarden.updates (ghi chú trong plugins/RoseGarden/config.yml): người chơi có quyền này sẽ nhận thông báo cập nhật phiên bản cho các plugin sử dụng thư viện RoseGarden khi check-updates: true.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm (items), rương quà (crates), tỷ lệ rơi (drop rates), menu giao diện (GUI), thế giới (worlds), quái vật (mobs) hay cửa hàng (shops) nào được định nghĩa trong plugins/RoseGarden. Thư mục chỉ gồm 2 tệp cấu hình .yml (config.yml và commands/rwd.yml) cùng 120 tệp .so và 120 tệp .lck.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Liên kết với PlayerPoints (PlayerPoints-3.3.3.jar): trên server server2_01e721c5 không có file JAR độc lập tên RoseGarden (jar_name: null), mà thư mục plugins/RoseGarden được tạo bởi thư viện RoseGarden nhúng bên trong plugin của Rosewood Development. Qua kiểm tra thư mục plugins/PlayerPoints, tệp plugins/PlayerPoints/commands/points.yml sử dụng đúng mẫu cấu trúc và chú thích của RoseGarden giống hệt plugins/RoseGarden/commands/rwd.yml.
- Liên quan cơ sở dữ liệu SQLite của PlayerPoints: trong plugins/PlayerPoints/config.yml, cấu hình mysql-settings.enabled đang là false nên PlayerPoints dùng SQLite (có 1 tệp .db trong plugins/PlayerPoints, tổng dung lượng thư mục là 57045887 byte). Đây nhiều khả năng là nguồn gốc sinh ra các tệp thư viện động .so và tệp khóa .lck bên trong plugins/RoseGarden mỗi lần khởi động server (suy luận từ loại tệp và dung lượng trung bình khoảng 1.07 MB mỗi tệp .so).

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Tích tụ 120 tệp .so và 120 tệp .lck (tổng cộng 128972627 byte, khoảng 123 MB): thư mục chỉ có 2 tệp cấu hình rất nhẹ nhưng lại chứa 240 tệp nhị phân và tệp khóa. Nếu mỗi lần khởi động hoặc tải lại server/plugin mà thư viện native (nhiều khả năng là driver SQLite JDBC) được giải nén thêm một cặp .so/.lck mới và không tự xóa bản cũ, dung lượng ổ cứng và số lượng inode sẽ tiếp tục phình to theo thời gian. Cần kiểm tra danh sách tên tệp .so/.lck trực tiếp trên ổ đĩa server và dọn dẹp các tệp cũ không còn được tiến trình JVM giữ khóa.
- Lệnh /rwd đang để enabled: true và priority: false: nếu không có nhu cầu cho Admin/Staff dùng lệnh thông tin/quản trị của Rosewood Development (/rwd) trong game, có thể cân nhắc tắt hoặc giới hạn qua plugin ẩn lệnh (server hiện có CommandHider) để tránh lộ thông tin thư viện plugin.
- Kiểm tra cập nhật mạng (check-updates: true): mỗi lần khởi động server sẽ phát sinh kết nối mạng kiểm tra phiên bản mới và gửi thông báo cho tài khoản có quyền rosegarden.updates. Nếu muốn server khởi động nhanh và tránh thông báo thừa trong game cho Staff, có thể chuyển check-updates: false khi đã chốt phiên bản ổn định.
- Phụ thuộc nền tảng giữa RoseGarden và PlayerPoints: vì không có JAR độc lập tên RoseGarden trong thư mục plugins, không được xóa nhầm toàn bộ thư mục plugins/RoseGarden khi đang chạy PlayerPoints-3.3.3.jar, nếu xóa thì cần giữ lại cấu hình và để plugin tự tạo lại khi khởi động.
